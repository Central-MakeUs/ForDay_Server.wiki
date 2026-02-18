# ForDay Query Optimization Playbook (GitHub Wiki)

> 이 문서는 홈/취미/피드/기록/리액션/스크랩 관련 API에서 발생한 **중복 조회, 오버페칭, 불필요 JOIN, 비효율 페이징/정렬, 불필요 SELECT 후 DML**을 제거한 최적화 전략을 정리한다.  
> 로그 기반으로 **개선 전/후 쿼리 형태**, **핵심 변경점**, **효과**를 표로 비교한다.

---

## 0) 공통 최적화 원칙 (Global Rules)

### 0-1. 엔티티 파라미터 → ID 파라미터
- **Before**: `countByUserAndHobby(User user, Hobby hobby)`  
  - JPA가 객체 그래프 해석을 위해 JOIN 또는 추가 SELECT를 유발할 수 있음
- **After**: `countByUserIdAndHobbyId(String userId, Long hobbyId)`  
  - **단일 테이블 + 인덱스 필터링**으로 끝나도록 유도

### 0-2. 조회 후 검증(자바) → DB에서 검증(조건 포함)
- **Before**: `findById(hobbyId)` 후 `verifyHobbyOwner(hobby, user)`  
  - LAZY 관계 접근 시 추가 SELECT 가능
- **After**: `findByIdAndUserId(hobbyId, userId)` 또는 `existsByIdAndUserIdAndStatus(...)`  
  - **권한/상태 검증을 DB 조건으로 한 번에 처리**

### 0-3. Fetch Join/Entity 로딩 → DTO Projection (필요 컬럼만)
- **Before**: 상세/검증 때문에 `users.*`, `activities.*` 등 불필요 컬럼까지 로딩
- **After**: 화면에 필요한 최소 필드만 select  
  - 전송량/메모리/영속성 컨텍스트 부담 감소

### 0-4. Offset 페이징 → No-Offset(커서) 페이징
- 기본 패턴:
  - `where id < :lastId order by id desc limit :size+1`
- 장점:
  - 데이터가 커져도 응답 시간이 안정적
  - 인덱스와 결합 시 **Zero Sort** 달성 가능

### 0-5. SELECT 후 DELETE/UPDATE → 조건 기반 벌크 DML
- **Before**: 존재 확인 SELECT → DELETE/UPDATE
- **After**: `delete ... where ...` / `update ... where ...`
  - 쿼리 1회로 단축 가능

---
# ForDay API Query Optimization Wiki (Full)

> ✅ 목표: “로그 기반으로 어떤 최적화를 했고, 왜 빨라졌는지”를 **Before/After/표/적용패턴**까지 한 문서로 정리  
> ✅ 원칙: **중복 조회 제거 / 불필요 JOIN 제거 / 권한검증 DB로 내리기 / Projection(DTO)로 오버페칭 제거 / No-Offset / Zero Sort / Bulk DML**

---

## 1) 홈 대시보드 조회

### 1-1. 문제 (Before) — Users 3회 + Count JOIN
- **Users 조회가 요청당 3회 이상** 발생  
  - 필터(JWT)에서 1회  
  - 서비스에서 1회  
  - 추가로 어느 레이어에서 1회(또는 Lazy 접근 트리거)
- **Count 용도인데 LEFT JOIN 포함** → 불필요 I/O

#### 문제 로그 (Before)
```sql
-- 사용자 인증 및 조회 (중복)
select * from users where social_id=?;
select * from users where social_id=?;
select * from users where social_id=?;

-- count에서 불필요 JOIN
select count(ar.activity_record_id)
from activity_records ar
left join user_hobbies h on h.user_hobby_id=ar.user_hobby_id
where ar.user_id=? and h.user_hobby_id=?;
```

### 1-2. 개선 (After) — Users 2회 + Count 단일 테이블
- 서비스에서 User 재조회 제거(인증 객체 재사용)  
- Count는 FK 조건만으로 계산 → **JOIN 제거**

#### 개선 로그 (After)
```sql
-- 사용자 조회 (필터 단계 2회로 축소)
select * from users where social_id=?;
select * from users where social_id=?;

-- JOIN 제거된 count
select count(ar.activity_record_id)
from activity_records ar
where ar.user_id=? and ar.user_hobby_id=?;
```

### 1-3. 개선 전/후 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| Users 조회 | 3회 이상 | 2회(인증 단계) | 중복 조회 감소 |
| Count 형태 | LEFT JOIN user_hobbies | activity_records 단독 WHERE | JOIN 제거로 I/O 감소 |
| 파라미터 | 엔티티 전달 가능성 | ID 기반 | JPA 조인/추가탐색 차단 |

### 1-4. 적용 패턴 (예시)
```java
@EqualsAndHashCode(of = "id", callSuper = false)
@Entity
public class User extends BaseTimeEntity {
  @Id
  @GeneratedValue(strategy = GenerationType.UUID)
  private String id;
}

@Query("""
  select count(ar)
  from ActivityRecord ar
  where ar.user.id = :userId
    and ar.hobby.id = :hobbyId
""")
long countByUserIdAndHobbyId(String userId, Long hobbyId);
```

---

## 2) 스티커판 조회

### 2-1. 문제 (Before) — Hobby 단건 조회 후 verify 단계에서 User 재조회 위험
- `getHobby(hobbyId)`로만 조회하면, **권한 검증이 자바 로직**으로 넘어감  
- `hobby.getUser()`가 LAZY라면, 검증 과정에서 **users 추가 SELECT**가 튈 수 있음

#### 문제 로그 (Before)
```sql
-- hobby 조회
select * from user_hobbies where user_hobby_id=?;

-- verifyHobbyOwner 과정에서 user 재조회 가능성(LAZY 접근)
select * from users where user_id=?;

-- 스티커 목록
select ar.activity_record_id, ar.sticker
from activity_records ar
where ar.user_hobby_id=? and ar.user_id=?
order by ar.created_at
limit ?,?;
```

### 2-2. 개선 (After) — Hobby 조회에 user_id 조건 포함(조회=권한검증)
- `where hobby_id=? and user_id=?`로 조회하면  
  - “취미가 존재한다” 자체가 “내 취미다”와 동일 의미  
  - verify 단계에서 Lazy 접근할 필요가 줄어듦

#### 개선 로그 (After)
```sql
-- hobby 조회에 user_id 조건 포함(권한 검증을 DB에서)
select * from user_hobbies where user_hobby_id=? and user_id=?;

-- 스티커 목록은 필요한 필드만
select ar.activity_record_id, ar.sticker
from activity_records ar
where ar.user_hobby_id=? and ar.user_id=?
order by ar.created_at
limit ?,?;
```

### 2-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| 권한 검증 | 조회 후 자바 검증(추가 SELECT 위험) | DB 조건으로 검증 | 추가 SELECT 차단 |
| Hobby 조회 | where hobby_id=? | where hobby_id=? and user_id=? | 보안 + 왕복 감소 |
| 데이터 추출 | 엔티티 접근 위험 | 필요한 컬럼만 | 오버페칭 제거 |

### 2-4. 적용 패턴
```java
@Query("""
  select h
  from Hobby h
  where h.id = :hobbyId
    and h.user.id = :userId
""")
Optional<Hobby> findByIdAndUserId(Long hobbyId, String userId);
```

---

## 3) 내 취미 설정 페이지 조회

### 3-1. 문제 (Before) — 상태별 Count 2회
- `IN_PROGRESS`, `ARCHIVED`를 각각 count → 네트워크 왕복 2회 + 테이블 스캔 2회

#### 문제 로그 (Before)
```sql
-- 목록
select user_hobby_id, hobby_name, hobby_time_minutes, execution_count, goal_days
from user_hobbies
where user_id=? and status=?
order by created_at desc;

-- 상태별 count 2회
select count(*) from user_hobbies where user_id=? and status='IN_PROGRESS';
select count(*) from user_hobbies where user_id=? and status='ARCHIVED';
```

### 3-2. 개선 (After) — GROUP BY로 Count 1회
#### 개선 로그 (After)
```sql
-- 목록 (동일)
select user_hobby_id, hobby_name, hobby_time_minutes, execution_count, goal_days
from user_hobbies
where user_id=? and status=?
order by created_at desc;

-- count 1회로 통합
select status, count(user_hobby_id)
from user_hobbies
where user_id=?
group by status;
```

### 3-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| Count 쿼리 수 | 2회 | 1회(GROUP BY) | 네트워크 왕복 감소 |
| 확장성 | 상태 추가 시 쿼리 증가 | 유지 | 유지보수 용이 |
| DB 작업량 | 상태별 반복 스캔 | 1회 스캔 후 그룹화 | 엔진 부담 감소 |

---

## 4) (드롭다운용) 특정 취미의 활동 목록 조회

### 4-1. 문제 (Before) — ORDER BY 중복 정렬
- 동일 컬럼이 2번 들어가면 DB는 정렬 계획을 불필요하게 복잡하게 잡을 수 있음

#### 문제 로그 (Before)
```sql
select user_activity_id, content, ai_recommended
from user_activities
where user_hobby_id=?
order by last_recorded_at desc, last_recorded_at desc, collected_sticker_num desc, content;
```

### 4-2. 개선 (After) — 중복 제거
#### 개선 로그 (After)
```sql
select user_activity_id, content, ai_recommended
from user_activities
where user_hobby_id=?
order by last_recorded_at desc, collected_sticker_num desc, content;
```

### 4-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| ORDER BY | 동일 컬럼 중복 정렬 | 중복 제거 | Sort 비용 감소 |
| 예측 가능성 | 플랜 불안정 가능 | 단순 플랜 | 안정적 |

### 4-4. Querydsl 예시
```java
.orderBy(
  activity.lastRecordedAt.desc().nullsLast(),
  activity.collectedStickerNum.desc(),
  activity.content.asc()
);
```

---

## 5) 활동 리스트 조회

### 5-1. 문제 (Before) — Hobby 로딩 + 자바 검증(권한/상태)
- Hobby 엔티티를 통째로 로딩 → 불필요 데이터 전송 + 영속성 컨텍스트 부담  
- 이후 권한/상태 검증은 자바에서 수행

#### Before 코드
```java
Hobby hobby = getHobby(hobbyId);
User currentUser = userUtil.getCurrentUser(user);

verifyHobbyOwner(hobby, currentUser);
checkHobbyInProgressStatus(hobby);

return activityRepository.getActivityList(hobby, currentUser);
```

### 5-2. 개선 (After) — exists로 “검증”만 빠르게
- 엔티티 로딩 없이 **exists(count>0)** 로 권한/상태 검증  
- 활동 조회도 ID 기반으로

#### After 코드
```java
User currentUser = userUtil.getCurrentUser(user);
String userId = currentUser.getId();

if (!hobbyRepository.existsByIdAndUserIdAndStatus(hobbyId, userId, HobbyStatus.IN_PROGRESS)) {
  throw new CustomException(ErrorCode.HOBBY_NOT_FOUND);
}

return activityRepository.getActivityList(hobbyId, userId);
```

### 5-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| Hobby 로딩 | 엔티티 전체 조회 | exists(가벼운 count) | 메모리/전송량 감소 |
| 권한/상태 검증 | 자바 로직 | DB 조건 | 왕복/추가 SELECT 차단 |
| 파라미터 | 엔티티 전달 | ID 전달 | JOIN 유발 차단 |

---

## 6) 사용자 취미 진행 상단탭 조회

### 6-1. 문제 (Before) — Count + List 분리
- 페이징 없이 전체 리스트를 이미 가져오는데 count를 따로 함 → 쿼리 1회 낭비

#### Before
```sql
select count(*) from user_hobbies where status=? and user_id=?;

select user_hobby_id, hobby_name, cover_image_url, status
from user_hobbies
where user_id=?
order by case when status=? then ? else 2 end, created_at desc;
```

### 6-2. 개선 (After) — List만 조회 후 메모리 count
#### After
```sql
select user_hobby_id, hobby_name, cover_image_url, status
from user_hobbies
where user_id=?
order by case when status=? then ? else 2 end, created_at desc;
```

### 6-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| Count 쿼리 | 별도 1회 | 제거 | 쿼리 1회 감소 |
| 적용 조건 | 페이징 없음 | 동일 | 단순화 |
| 주의 | 페이징 생기면 필요 | 상황별 분기 | 설계 명확 |

---

## 7) 사용자 피드 목록 조회

### 7-1. 통계(UserRecordCount) 조회 최적화 — 엔티티 로딩 제거
- **Before:** 엔티티 전체 로딩 후 recordCount만 꺼냄  
- **After:** recordCount 단일 컬럼 Projection

#### Before / After
```java
// Before
Optional<UserRecordCount> opt = userRecordCountRepository.findById(userId);
int totalFeedCount = opt.map(UserRecordCount::getRecordCount).orElse(0);

// After
int totalFeedCount = userRecordCountRepository.findRecordCountByUserId(userId).orElse(0);
```

### 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| 조회 형태 | 엔티티 전체 로딩 | 단일 컬럼 Projection | 전송량/객체 생성 감소 |
| 코드 | 분기/객체 처리 | 한 줄 | 가독성 향상 |

### 7-2. No-Offset + Zero Sort (인덱스 기반 정렬)
- `activity_record_id < lastId` 형태의 커서 조건  
- 정렬(`order by id desc`)이 인덱스로 커버되면 **filesort 없이** 빠름

#### Query
```sql
select activity_record_id, image_url, sticker, created_at
from activity_records
where user_id=? and user_hobby_id=? and activity_record_id < ?
order by activity_record_id desc
limit ?;
```

#### 권장 인덱스(MySQL)
```sql
create index ix_ar_user_hobby_record_desc
on activity_records(user_id, user_hobby_id, activity_record_id desc);
```

---

## 8) 내 활동 기록 상세 조회

### 8-1. 문제 (Before) — Fetch Join로 과도한 컬럼 로딩
- 상세 화면에 필요 없는 users의 이메일/소셜ID 등까지 전부 로딩될 수 있음  
- 엔티티 로딩은 영속성 컨텍스트 비용도 증가

#### Before
```sql
select ar.*, u.*, a.*
from activity_records ar
join users u on u.user_id=ar.user_id
join user_activities a on a.user_activity_id=ar.user_activity_id
where ar.activity_record_id=?;
```

### 8-2. 개선 (After) — DTO Projection으로 최소 컬럼만
#### After
```sql
select
  ar.activity_record_id, ar.image_url, ar.memo, ar.sticker, ar.created_at, ar.visibility,
  u.user_id, u.nickname, u.profile_image_url,
  a.content
from activity_records ar
join users u on u.user_id=ar.user_id
join user_activities a on a.user_activity_id=ar.user_activity_id
where ar.activity_record_id=?;
```

### 8-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| 조회 컬럼 | users.*, activities.* 포함 | 최소 필드만 | 전송량 대폭 감소 |
| 보안 | 이메일/소셜ID 포함 위험 | 공개 필드만 | 민감정보 차단 |
| 메모리 | 엔티티 영속화 부담 | 비영속 DTO | GC/메모리 감소 |

---

## 9) 새로 반응한 사용자 목록 조회 (리액션 유저 리스트)

### 9-1. 문제 (Before) — 컬럼 과다 + Offset 위험
- reactions/users의 모든 컬럼을 가져오면 네트워크/메모리 비용 증가  
- Offset 페이징은 페이지가 깊어질수록 느려질 수 있음

#### Before
```sql
select arr.*, ru.*
from activity_record_reactions arr
join users ru on ru.user_id=arr.reacted_user_id
where arr.activity_record_id=?
order by arr.created_at desc
limit ?;
```

### 9-2. 개선 (After) — DTO Projection + No-Offset + DB에서 isNew 계산 + 벌크 update
- 커서 방식: `ru.user_id > ?`  
- isNew는 DB에서 `case when`으로 계산  
- 읽음 처리도 벌크 update로

#### After
```sql
select
  ru.user_id, ru.nickname, ru.profile_image_url,
  arr.created_at,
  case when (?=? and arr.read_writer=0) then 1 else 0 end as is_new
from activity_record_reactions arr
join users ru on ru.user_id=arr.reacted_user_id
where arr.activity_record_id=?
  and arr.reaction_type=?
  and ru.user_id > ?
order by arr.read_writer, arr.created_at desc
limit ?;

update activity_record_reactions
set read_writer=1
where activity_record_id=?
  and reaction_type=?;
```

### 9-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| 조회 컬럼 | ru.*, arr.* | 최소 필드만 | 네트워크/메모리 감소 |
| 페이징 | Offset 가능성 | No-Offset 커서 | 대용량에서도 안정 |
| isNew 계산 | 자바 처리 | DB case | 서버 CPU 절감 |
| 읽음 처리 | 개별 처리 가능성 | 벌크 update | 쿼리 단순화 |

---

## 10) 리액션 취소 (삭제)

### 10-1. 문제 (Before) — SELECT 후 DELETE (2단계)
#### Before
```sql
select * from activity_record_reactions
where activity_record_id=? and reacted_user_id=? and reaction_type=?;

delete from activity_record_reactions
where activity_record_reaction_id=?;
```

### 10-2. 개선 (After) — 조건 기반 벌크 delete (1단계)
#### After
```sql
delete from activity_record_reactions
where activity_record_id=?
  and reacted_user_id=?
  and reaction_type=?;
```

### 10-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| 쿼리 수 | 2회(SELECT+DELETE) | 1회(DELETE) | 왕복 1회 절감 |
| 구현 | 엔티티 필요 | 엔티티 불필요 | 코드 단순 |
| 성능 | 조회 비용 포함 | 인덱스로 즉시 삭제 | 응답 시간 감소 |

---

## 11) 스크랩 등록 (최종 패턴)

### 핵심 전략 요약
- 1) 기록 존재/작성자/삭제 여부를 **최소 컬럼 join**으로 한 번에 조회  
- 2) 친구/차단 관계는 **OR 1회 통합 조회**  
- 3) 중복 체크는 스크랩 테이블에서 **단독 count**  
- 4) 저장은 **바로 insert**

#### After 로그 패턴
```sql
-- 1) 기록 존재/작성자/삭제 여부 최소 조회
select ar.activity_record_id, ar.visibility, u.user_id, u.deleted
from activity_records ar
join users u on u.user_id=ar.user_id
where ar.activity_record_id=?;

-- 2) 친구관계/차단관계 통합 조회(OR)
select fr.*
from friend_relations fr
where (fr.requester_id=? and fr.target_id=?)
   or (fr.requester_id=? and fr.target_id=?);

-- 3) 중복 스크랩 존재 여부 (단일 테이블 count)
select count(*)>0
from activity_record_scraps
where activity_record_id=? and user_id=?;

-- 4) insert
insert into activity_record_scraps(activity_record_id, created_at, updated_at, user_id)
values(?,?,?,?);
```

### 비교(정성 요약)
| 항목 | Before(일반적 문제 패턴) | After(현재 패턴) | 개선 효과 |
|---|---|---|---|
| 기록 검증 | 과도한 엔티티 로딩 가능 | 최소 컬럼 join | 전송량 감소 |
| 관계 확인 | 관계별 여러 번 조회 | OR 1회 통합 | 쿼리 수 감소 |
| 중복 체크 | 조인/엔티티 접근 가능 | 단독 count | 즉시 판별 |
| 저장 | 불필요 조회 동반 가능 | 바로 insert | 단순/빠름 |

---

## 12) 활동 추가 (Bulk Insert)

### 12-1. 문제 (Before) — N개의 활동 추가 시 N번 insert
```sql
insert into user_activities(...) values(...);
insert into user_activities(...) values(...);
insert into user_activities(...) values(...);
-- N번 반복
```

### 12-2. 개선 (After) — JdbcTemplate batchUpdate
```java
@Repository
@RequiredArgsConstructor
public class ActivityBulkRepository {
  private final JdbcTemplate jdbcTemplate;

  public void bulkInsertActivities(List<Activity> activities) {
    String sql = """
      insert into user_activities
      (ai_recommended, content, user_hobby_id, user_id, created_at, updated_at, collected_sticker_num)
      values (?, ?, ?, ?, now(), now(), 0)
    """;

    jdbcTemplate.batchUpdate(sql, new BatchPreparedStatementSetter() {
      @Override
      public void setValues(PreparedStatement ps, int i) throws SQLException {
        Activity a = activities.get(i);
        ps.setBoolean(1, a.isAiRecommended());
        ps.setString(2, a.getContent());
        ps.setLong(3, a.getHobby().getId());
        ps.setString(4, a.getUser().getId());
      }

      @Override
      public int getBatchSize() { return activities.size(); }
    });
  }
}
```

### 12-3. 비교
| 항목 | JPA save 반복 | JdbcTemplate batchUpdate | 개선 효과 |
|---|---|---|---|
| 쿼리 | N번 insert | 배치로 묶음 처리 | 통신 횟수 감소 |
| 성능 | N 증가 시 급격히 느려짐 | 대량에서도 안정 | 처리량 증가 |
| 편의 | 높음 | SQL 작성 필요 | 트레이드오프 |

---

## 13) 활동 수정 (Dynamic Update)

### 13-1. 문제 (Before) — 변경 컬럼 1개인데 모든 컬럼 업데이트
```sql
update user_activities
set ai_recommended=?, collected_sticker_num=?, content=?, created_at=?, user_hobby_id=?, last_recorded_at=?, updated_at=?, user_id=?
where user_activity_id=?;
```

### 13-2. 개선 (After) — @DynamicUpdate로 변경 컬럼만 업데이트
```sql
update user_activities
set content=?, updated_at=?
where user_activity_id=?;
```

### 13-3. 비교
| 항목 | Before | After | 개선 효과 |
|---|---|---|---|
| UPDATE 폭 | 모든 컬럼 | 변경 컬럼만 | 락/로그 부담 감소 |
| 네트워크 | 큰 쿼리 | 작은 쿼리 | 전송량 감소 |
| 안전성 | 불필요 값 재기록 | 최소 변경 | 충돌 위험 감소 |

### 적용
```java
@Entity
@DynamicUpdate
public class Activity {
  // ...
}
```
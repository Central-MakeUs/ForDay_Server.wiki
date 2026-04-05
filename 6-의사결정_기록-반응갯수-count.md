# 🚀 의사결정: 기록 반응 갯수(Reaction Count) 관리 전략

이 문서는 기록(Record)에 대한 반응(Reaction) 갯수를 효율적이고 정확하게 관리하기 위한 설계 결정을 다룹니다.

---

## 1. 문제 인식 (Problem)

기록별 반응 갯수는 사용자들이 빈번하게 조회하는 데이터입니다.

- **조회 비용 문제:** 조회 시점마다 전체 반응 수와 각 타입별 반응 수를 실시간으로 집계(`COUNT`)하면 트래픽이 몰릴 경우 DB에 큰 부하가 발생할 수 있습니다.
- **해결 방향:** 반응이 생성/삭제될 때마다 반응 수를 **미리 갱신(Pre-aggregation)** 하는 방식으로 조회 비용을 최소화합니다.

---

## 2. 기술 선택 및 근거

### 요구사항 분석

| 항목 | 내용 |
| :--- | :--- |
| **쓰기 트래픽** | 비교적 크지 않음 |
| **데이터 일관성** | 매우 중요 — 실제 반응 목록과 반응 수가 **정확히 일치**해야 함 |

### 선택: 관계형 DB 트랜잭션 + 비관적 락(Pessimistic Lock)

데이터 일관성이 최우선이고 쓰기 트래픽이 과도하지 않으므로, **Redis 캐시나 이벤트 기반 집계 대신 RDB 트랜잭션**을 활용하는 것이 적합하다고 판단했습니다.

- **단일 트랜잭션 처리:** 반응 테이블의 데이터 생성/삭제와 반응 수 갱신을 **하나의 트랜잭션**으로 묶어 원자성을 보장합니다.
- **Record Lock (비관적 락):** `UPDATE` 쿼리 수행 시 해당 레코드에 락을 걸어 **경쟁 상태(Race Condition)를 방지**하고 데이터 무결성을 확보합니다.

---

## 3. 구현 상세 (Implementation)

### 3-1. 반응 등록 메인 플로우
```java
@Transactional
public ReactToRecordResDto reactToRecord(
        Long recordId,
        RecordReactionType type,
        CustomUserDetails user
) {
    // 현재 로그인한 사용자 조회
    User currentUser = userUtil.getCurrentUser(user);
    // 기록 조회 + 삭제 여부 검증
    ReportActivityRecordDto record = getValidRecord(recordId);
    // 차단 여부, 친구 관계, 공개 범위 등 접근 권한 검증
    validateAccess(record, currentUser);
    // 동일 유저의 동일 타입 리액션 중복 여부 체크
    validateDuplicateReaction(recordId, currentUser.getId(), type);
    // 리액션 엔티티 생성 및 반응 수 갱신 (단일 트랜잭션)
    saveReactionAndUpdateReactionCount(recordId, currentUser.getId(), type);
    // 리액션 증가에 따른 랭킹 점수 업데이트 (Redis)
    updateRanking(record.getRecordId());

    return new ReactToRecordResDto("반응이 정상적으로 등록되었습니다.", type, recordId);
}
```

### 3-2. 반응 저장 및 반응 수 갱신 (단일 트랜잭션)
```java
private void saveReactionAndUpdateReactionCount(Long recordId, String userId, RecordReactionType type) {

    ActivityRecordReaction reaction = ActivityRecordReaction.builder()
            .activityRecord(activityRecordRepository.getReferenceById(recordId))
            .reactedUser(userRepository.getReferenceById(userId))
            .reactionType(type)
            .readWriter(false)
            .build();

    recordReactionRepository.save(reaction);

    // 반응 수 증가 시도
    int result = recordReactionCountRepository.increaseCount(recordId, type.toString());

    if (result == 0) {
        // UPDATE된 레코드가 없다 = 해당 기록에 아직 반응이 없음 → 초기 레코드 생성
        recordReactionCountRepository.save(
                ActivityRecordReactionCount.init(recordId, type)
        );
    }
}
```

> **핵심 포인트:** `increaseCount()`가 0을 반환하면 해당 기록의 반응 카운트 레코드가 존재하지 않는다는 의미이므로, `init()`으로 초기 레코드를 생성합니다.

### 3-3. 반응 수 증가/감소 Repository (Native Query)
```java
public interface ActivityRecordReactionCountRepository extends JpaRepository<ActivityRecordReactionCount, Long> {

    @Modifying
    @Query(value =
        "UPDATE record_reaction_count " +
        "SET total_count = total_count + 1, " +
        "    awesome_count  = awesome_count  + CASE WHEN :type = 'AWESOME'  THEN 1 ELSE 0 END, " +
        "    great_count    = great_count    + CASE WHEN :type = 'GREAT'    THEN 1 ELSE 0 END, " +
        "    amazing_count  = amazing_count  + CASE WHEN :type = 'AMAZING'  THEN 1 ELSE 0 END, " +
        "    fighting_count = fighting_count + CASE WHEN :type = 'FIGHTING' THEN 1 ELSE 0 END " +
        "WHERE record_id = :recordId",
        nativeQuery = true)
    int increaseCount(@Param("recordId") Long recordId, @Param("type") String type);

    @Modifying
    @Query(value =
        "UPDATE record_reaction_count " +
        "SET total_count = total_count - 1, " +
        "    awesome_count  = awesome_count  - CASE WHEN :type = 'AWESOME'  THEN 1 ELSE 0 END, " +
        "    great_count    = great_count    - CASE WHEN :type = 'GREAT'    THEN 1 ELSE 0 END, " +
        "    amazing_count  = amazing_count  - CASE WHEN :type = 'AMAZING'  THEN 1 ELSE 0 END, " +
        "    fighting_count = fighting_count - CASE WHEN :type = 'FIGHTING' THEN 1 ELSE 0 END " +
        "WHERE record_id = :recordId",
        nativeQuery = true)
    int decreaseCount(@Param("recordId") Long recordId, @Param("type") String type);
}
```

> **`CASE WHEN` 전략:** 단일 `UPDATE` 쿼리로 `total_count`와 타입별 카운트를 동시에 갱신합니다. DB 왕복 횟수를 최소화하면서 원자적으로 처리됩니다.

---

## 4. 데이터 흐름 요약
```
사용자 반응 요청
      │
      ▼
@Transactional 시작
      │
      ├─ 1. ActivityRecordReaction 엔티티 저장 (INSERT)
      │
      ├─ 2. record_reaction_count UPDATE (비관적 락)
      │       │
      │       └─ result == 0 이면 → 초기 레코드 INSERT
      │
      ▼
트랜잭션 커밋 → 반응 목록 & 반응 수 동시 확정
```
---

## 5. 설계 결정 요약

| 항목 | 결정 내용 |
| :--- | :--- |
| **집계 방식** | 실시간 `COUNT` 대신 **Pre-aggregation** (이벤트 시점 갱신) |
| **일관성 보장** | 반응 저장 + 카운트 갱신을 **단일 트랜잭션**으로 처리 |
| **동시성 제어** | `UPDATE` 기반 **Record Lock(비관적 락)** 으로 경쟁 상태 방지 |
| **초기화 처리** | `UPDATE` 결과가 0이면 `init()` 으로 카운트 레코드 신규 생성 |
| **쿼리 효율** | `CASE WHEN` 단일 쿼리로 타입별 카운트 원자적 갱신 |
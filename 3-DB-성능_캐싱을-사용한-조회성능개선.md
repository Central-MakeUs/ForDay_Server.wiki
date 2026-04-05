# 🚀 DB 성능: 캐싱을 사용한 조회 성능 개선

이 문서는 조회 빈도가 높은 API에 **Redis 캐싱**을 적용하여 응답 속도를 개선한 과정을 다룹니다.

---

## 1. 캐싱 적용 대상 및 선정 이유

모든 API에 캐싱을 적용하는 것은 오히려 데이터 정합성 문제를 유발할 수 있습니다. 아래 기준으로 캐싱 대상을 선정했습니다.

| API | 선정 이유 |
| :--- | :--- |
| **활동 목록 조회** | 홈 화면, 기록 화면 등 다양한 페이지에서 반복 호출되는 고빈도 조회 API |
| **스티커판 조회** | 홈 화면에 상시 노출되며, 기록이 추가되기 전까지 데이터 변경 가능성이 낮음 |
| **유저 피드 (본인만)** | 타인의 피드는 조회자의 관계(공개/친구/비공개)에 따라 결과가 달라지므로 **본인 피드에만 캐싱 적용** |

---

## 2. 성능 개선 결과

| API | 적용 전 | 적용 후 | 개선율 |
| :--- | ---: | ---: | ---: |
| **스티커판 조회** | 127ms | 35ms | ⬇️ **약 72% 단축** |
| **유저 본인 피드** | 979ms | 68ms | ⬇️ **약 93% 단축** |
| **활동 목록 조회** | 167ms | 38ms | ⬇️ **약 77% 단축** |

---

## 3. 구현 상세

### 3-1. 활동 목록 조회 캐싱 (`ActivityCacheService`)
```java
@Cacheable(
        value = "hobbyActivities",
        key = "#userId + ':' + #hobbyId + ':' + (#size ?: 10)",
        unless = "#result == null"
)
public GetHobbyActivitiesResDto getHobbyActivitiesCached(Long hobbyId, String userId, Integer size) {
    return activityRepository.getHobbyActivities(hobbyId, size);
}
```

**캐시 무효화 — 트랜잭션 커밋 이후 실행**
```java
public void evictCacheAfterCommit(String userId, Long hobbyId) {
    if (TransactionSynchronizationManager.isActualTransactionActive()) {
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                evictAllSizeHobbyActivitiesCache(userId, hobbyId);
            }
        });
    } else {
        evictAllSizeHobbyActivitiesCache(userId, hobbyId);
    }
}

private void evictAllSizeHobbyActivitiesCache(String userId, Long hobbyId) {
    String pattern = String.format(CacheConstants.HOBBY_ACTIVITIES_KEY_PATTERN, userId, hobbyId);
    Set<String> keys = redisTemplate.keys(pattern);

    if (keys != null && !keys.isEmpty()) {
        redisTemplate.delete(keys);
        log.info("[Redis] 패턴 캐시 제거 완료 - 패턴: {}, 제거된 키 개수: {}", pattern, keys.size());
    } else {
        log.info("[Redis] 제거할 캐시가 없습니다 - 패턴: {}", pattern);
    }
}
```

---

### 3-2. 스티커판 조회 캐싱 (`StickerInfoCacheService`)
```java
@Cacheable(
        value = "stickers",
        key = "#hobbyId + ':' + #userId + ':p' + #page + ':s' + #size",
        unless = "#result == null"
)
public List<GetStickerInfoResDto.StickerDto> getCachedStickers(Long hobbyId, Integer page, Integer size, String userId) {
    return activityRecordRepository.getStickerInfo(hobbyId, page, size, userId);
}
```

**캐시 무효화 — 스티커 & 피드 캐시 동시 제거**
```java
public void evictRecordCache(Long hobbyId, String userId) {
    if (TransactionSynchronizationManager.isActualTransactionActive()) {
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override
            public void afterCommit() {
                executeEvict(hobbyId, userId);
            }
        });
    } else {
        executeEvict(hobbyId, userId);
    }
}

private void executeEvict(Long hobbyId, String userId) {
    String stickerPattern = String.format(CacheConstants.STICKER_KEY_PATTERN, hobbyId, userId);
    String feedPattern = String.format(CacheConstants.USER_FEED_KEY_PATTERN, userId);

    deleteKeysByPattern(stickerPattern);
    deleteKeysByPattern(feedPattern);
}

private void deleteKeysByPattern(String pattern) {
    Set<String> keys = redisTemplate.keys(pattern);
    if (keys != null && !keys.isEmpty()) {
        redisTemplate.delete(keys);
    }
}
```

---

### 3-3. 유저 피드 조회 캐싱 — 본인 피드만 적용
```java
@Cacheable(
        value = "userFeed",
        key = "#user.user.id + ':' + T(java.util.Objects).hashCode(#hobbyIds) + ':' + (#lastRecordId ?: 0) + ':' + #feedSize",
        condition = "#userId == null",
        unless = "#result == null"
)
@Transactional(readOnly = true)
public GetUserFeedListResDto getUserFeedList(
        List<Long> hobbyIds, Long lastRecordId, Integer feedSize,
        CustomUserDetails user, String userId
) {
    User currentUser = userUtil.getCurrentUser(user);
    String currentUserId = currentUser.getId();

    TargetUserInfo targetInfo = resolveTargetUserInfo(currentUserId, userId, currentUser);

    Long totalFeedCount = (lastRecordId == null)
            ? activityRecordRepository.countRecordByHobbyIds(hobbyIds, targetInfo.user().getId())
            : null;

    List<GetUserFeedListResDto.FeedDto> feedList = activityRecordRepository.findUserFeedList(
            hobbyIds, lastRecordId, feedSize + 1,
            targetInfo.user().getId(), targetInfo.visibilities(), currentUserId
    );

    processFeedThumbnailUrls(feedList);

    return GetUserFeedListResDto.of(feedList, totalFeedCount, feedSize);
}
```

> **`condition = "#userId == null"` 의 의미**
>
> `userId` 파라미터가 `null`인 경우 = 본인 피드 조회 요청입니다.
> 타인의 피드는 조회자와의 관계(공개 / 친구 / 비공개)에 따라 반환되는 목록이 달라지므로, 캐싱 시 데이터 노출 오류가 발생할 수 있습니다. 이를 방지하기 위해 **본인 피드 요청일 때만 캐싱**을 적용했습니다.

---

## 4. 캐시 무효화 전략

캐시된 데이터가 실제 DB와 불일치하는 것을 방지하기 위해 **트랜잭션 커밋 이후 캐시를 무효화**하는 전략을 사용합니다.
```
데이터 변경 요청 (기록 추가/삭제 등)
      │
      ▼
@Transactional 시작
      │
      ├─ DB 데이터 변경 (INSERT / DELETE)
      │
      ▼
트랜잭션 커밋 완료
      │
      ▼
TransactionSynchronization.afterCommit()
      │
      └─ Redis 캐시 패턴 매칭 후 일괄 삭제 (keys + delete)
```

> **왜 `afterCommit()`인가?**
> 트랜잭션 롤백 시에도 캐시가 삭제되면 불필요한 캐시 미스가 발생합니다. DB 커밋이 확정된 이후에만 캐시를 제거하여 **데이터 정합성과 캐시 효율을 동시에 확보**합니다.

---

## 5. 설계 결정 요약

| 항목 | 결정 내용 |
| :--- | :--- |
| **캐시 저장소** | Redis (`@Cacheable` + `StringRedisTemplate`) |
| **캐시 키 전략** | `userId:hobbyId:size` 등 복합 키로 사용자/조건별 캐시 분리 |
| **무효화 시점** | `TransactionSynchronization.afterCommit()` — 커밋 확정 후 제거 |
| **무효화 방식** | 패턴 매칭(`keys`)으로 size/page 변형 키 일괄 삭제 |
| **피드 캐싱 범위** | visibility 문제로 **본인 피드만** 캐싱 (`condition = "#userId == null"`) |
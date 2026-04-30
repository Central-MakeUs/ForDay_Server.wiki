# 이미지 리사이즈 사용 전략 (S3 Event + Lambda + Spring 연동)

본 서비스는 이미지 업로드 이후 썸네일/리사이즈 이미지를 자동 생성하기 위해  
**S3 이벤트 트리거 기반 Lambda 리사이즈**를 기본으로 사용하고,  
특정 케이스(커버 생성 등)는 **Spring에서 Lambda를 동기 호출**하여 “즉시 결과”를 보장한다.

---

## 1) 기본 리사이즈 파이프라인 (자동 처리)

### 전체 흐름

```
[Client / Server]
  1) S3에 원본 업로드 (PUT)
        ↓
[S3 /temp/...]
  2) ObjectCreated:Put 이벤트 발생
        ↓
[Lambda (Node.js + sharp)]
  3) 다운로드 → 리사이즈 → 저장
        ↓
[S3 /resized/...]
```

---

## 2) S3 Key 전략 (폴더 규칙)

### 원본 업로드 위치
- `/temp/` 아래에만 업로드되도록 규칙화

목적:
- **무한 루프 방지** (resized 저장이 다시 트리거되는 것 차단)
- 이벤트 범위 명확화

Lambda는 아래 조건으로 실행을 제한한다.

- `srcKey`가 `/temp/` 포함하지 않으면 즉시 종료

---

## 3) 저장 경로 변환 규칙

Lambda에서 저장 경로는 “temp → resized”로 변환한다.

```
dstKey = srcKey.replace('/temp/', '/resized/')
```

이렇게 하면 업로드 위치 규칙만 지키면 리사이즈 경로가 자동으로 맞춰진다.

---

## 4) 용도별 리사이즈 크기 정책

파일 경로에 포함된 타입에 따라 width를 다르게 설정한다.

- `profile_image` → 120px
- `activity_record` → 240px
- `cover_image` → 100px
- 기본값 → 300px

목적:
- 화면 목적에 맞는 최소 용량 제공
- 서버/클라에서 리사이즈 로직 제거

---

## 5) Lambda Layer 전략 (sharp 포함)

Lambda 런타임에 sharp를 직접 포함하면 배포/용량 이슈가 생기기 쉬워  
**Layer로 sharp를 분리**해서 재사용한다.

- Runtime: Node.js
- Architecture: x86_64
- Layer: sharp layer zip 업로드

장점:
- 함수 코드 단순화
- sharp 업데이트/재사용 편리
- 패키지 크기 관리 용이

---

# 6) Spring 연동 전략 (S3에 이미지를 업로드 하지 않고 기존 이미지를 복사하여 리사이즈를 생성해야 하는 경우)

- 일반적으로 Lambda 함수는 클라이언트에서 PUT 요청으로 원본 이미지를 업로드했을 경우 호출되며 이때 이벤트가 발생하여 리사이즈 이미지가 생성된다.
- 하지만, 서비스에서 기록 이미지를 기반으로 취미 대표 사진을 설정하는 경우에는 클라이언트에서의 이미지 업로드를 통해 원본 이미지가 업로드 되는 것이 아니라 기록 이미지를 커버이미지용 원본으로 복사하여 원본 이미지가 만들어진다. 이 경우에는 서버에서 직접 Lambda함수를 invoke하여 복사된 이미지에 대한 리사이즈가 적용되도록 한다. 

대표 케이스: **커버 이미지 생성(SET_COVER)**

---

## 6-1) 커버 생성 로직: “복사 → 리사이즈 → 즉시 사용”

### 처리 흐름

1) 최근 기록 이미지(activity_record/temp)에서 원본 key 추출  
2) cover 전용 key로 복사  
3) cover용 resized 목표 key 생성  
4) Lambda 동기 호출로 리사이즈 수행  
5) cover url 반환

---

## 6-2) Key 변환 규칙 (커버 생성)

### 원본 기록 이미지
```
activity_record/temp/...
```

### 커버 원본 위치로 복사
```
cover_image/temp/...
```

### 커버 썸네일(리사이즈) 저장 위치
```
cover_image/resized/thumb/...
```

코드 기준 변환:

```
newCoverKey     = srcKey.replace("activity_record/temp/", "cover_image/temp/")
resizedCoverKey = newCoverKey.replace("/temp/", "/resized/thumb/")
```

---

## 6-3) Lambda 동기 호출 (REQUEST_RESPONSE)

Spring은 아래 Invoker를 통해 Lambda를 **동기 호출**한다.

- InvocationType: `REQUEST_RESPONSE`
- payload: action + srcKey + dstKey

예시 payload:
```
{
  "action": "SET_COVER",
  "srcKey": "cover_image/temp/...",
  "dstKey": "cover_image/resized/thumb/..."
}
```

동기 호출을 쓰는 이유:
- 커버 이미지는 UI에서 즉시 노출되는 경우가 많아
- “나중에 생성됨” 상태를 만들기보다
- 요청 흐름 안에서 생성 완료를 보장하는 편이 안정적

---

## 6-4) 에러 처리 전략

Lambda가 런타임 에러/throw를 반환하면
- `functionError()`로 감지
- payload를 포함해 예외 처리

즉, 커버 생성은 “성공/실패가 즉시 확정되는” 동작으로 설계된다.

---

## 7) 최종 정리: 2계층 리사이즈 전략

### A. 자동 리사이즈(기본)
- `/temp` 업로드 → S3 이벤트 → Lambda 자동 리사이즈
- 대다수 이미지 처리에 사용
- 서버 개입 최소화

### B. 동기 리사이즈(특수)
- 커버 생성처럼 클라이언트에서 원본 이미지를 업로드 하지 않는 경우
- Spring이 Lambda를 직접 호출해 완료 보장

> 즉, 본 서비스의 이미지 전략은  
> “자동 비동기 파이프라인 + 필요 시 동기 보장”의 하이브리드 구조다.

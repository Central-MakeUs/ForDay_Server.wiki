# FastAPI 연동 설계 (Spring ↔ AI 서버)

본 서비스는 AI 기능을 Spring 서버 내부에서 직접 처리하지 않고  
**외부 FastAPI AI 서버와 HTTP 통신 방식으로 연동**한다.

목표:
- AI 장애와 서비스 장애 분리
- AI 서버 독립 배포/스케일링
- 비용 제어 및 캐싱 전략 적용
- 백엔드는 결과 활용에만 집중

---

## 전체 호출 흐름

```
Client
  ↓
Spring Server (인증/검증/비즈니스)
  ↓
FastAPI AI Server (추천/요약/카드 생성)
  ↓
OpenAI
  ↓
Spring Server (저장/가공)
  ↓
Client 응답
```

---

# 1. 활동 추천 연동

## 처리 순서

1) 사용자 검증
- 취미 소유자 확인
- 진행중 취미 상태 확인

2) 호출 제한 체크
- 하루 호출 횟수 증가 및 조회

3) FastAPI 요청 DTO 생성
4) 추천 API 호출
5) 결과 검증 및 저장
6) 사용자 요약 문구 결합
7) 응답 반환

---

## 요청 데이터 구성

```
userId
userHobbyId
hobbyName
hobbyPurpose
hobbyTimeMinutes
executionCount
goalDays
```

---

## 응답 처리

AI 서버 응답:
- 활동 리스트

Spring 처리:
- 추천 활동 DB 저장
- 사용자 요약 문구 결합
- 호출 횟수 반환

---

## 호출 실패 처리

예외 발생 시:
- 호출 횟수 롤백
- 서비스 에러 반환

---

# 사용자 요약 캐싱 전략 (Redis)

추천 호출 시 매번 요약 생성하면 비용이 증가하므로  
**사용자 요약 문구는 Redis에 캐싱한다.**

---

## 캐싱 규칙

| 항목 | 값 |
|----|----|
| Key | ai:user:summary:text:{socialId}:{hobbyId} |
| TTL | 7일 |
| 조건 | 기록 5개 이상일 때만 생성 |

---

## 동작 흐름

```
요약 요청
  ↓
Redis 조회
  ↓
있음 → 반환
없음 → FastAPI 호출 → 저장 → 반환
```

---

## 예외 처리
- FastAPI 실패 시 빈 문자열 반환
- 서비스 흐름 중단하지 않음

---

# 2. 사용자 요약 연동

## 요청
```
POST /ai/summary
```

## 처리 로직
1) Redis 존재 여부 확인
2) 없으면 FastAPI 호출
3) 결과 Redis 저장 (7일)
4) 추천 응답에 결합

---

# 3. 취미 카드 생성 연동

## 처리 순서

1) FastAPI에 카드 문구 생성 요청
2) 응답 검증
3) 카드 이미지 생성
4) DB 저장

---

## FastAPI 요청

```
POST /ai/hobby-card/content
```

입력:
```
userHobbyId
```

출력:
```
content (한 줄 카드 문구)
```

---

## 이미지 처리 전략

카드 생성 시 기존 기록 이미지 활용

우선순위:

1. 취미 대표 이미지
2. 최근 기록 이미지
3. 기본 이미지

이후 S3 내부 복사 수행

```
cover_image/temp/ → hobby_card/temp/
```

목적:
- 원본 유지
- 카드용 이미지 분리 관리

---

## 실패 처리

AI 실패 시:
- Redis 기록 삭제
- 카드 생성 중단
- 서비스 예외 반환

---

# 연동 설계 의도

## 역할 분리

| 영역 | 역할 |
|----|----|
| Spring | 인증/검증/저장/비즈니스 |
| FastAPI | AI 생성 |
| OpenAI | 텍스트 생성 |

---

## 장점

- AI 장애가 서비스 전체 장애로 이어지지 않음
- LLM 모델 교체 시 Spring 수정 불필요
- AI 서버만 독립 확장 가능
- 비용 높은 기능 캐싱 가능

---

## 최종 구조

```
Spring = 오케스트레이터
FastAPI = AI 엔진
OpenAI = 모델
```

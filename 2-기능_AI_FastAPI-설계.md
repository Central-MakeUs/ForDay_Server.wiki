# FastAPI AI 서버 설계 (추천 / 요약 / 취미카드)

본 서비스의 AI 기능은 Spring 백엔드와 분리된 **FastAPI 마이크로서비스**로 구성되어 있다.  
역할은 추천 / 요약 / 카드 문구 생성과 같은 **LLM 기반 텍스트 생성 기능을 독립적으로 제공**하는 것이다.

---

## 설계 목표

- LLM 호출 로직 분리 (서버 장애 및 배포 영향 최소화)
- 사용자 기록 기반 컨텍스트 추천
- 출력 형식 강제 (프론트 연동 안정성 확보)
- Router와 비즈니스 로직 분리

---

## 전체 구조

```
Spring API → FastAPI AI 서버 → OpenAI
            ↓
           DB 조회
```

Spring 서버는 사용자 인증 및 데이터 관리 역할을 담당하고  
FastAPI 서버는 AI 생성 처리만 담당한다.

---

## 폴더 구조

```
app/
  router/
    activity_router.py        # API 엔드포인트 정의
  service/
    activity_service.py       # 추천/요약/카드 생성 로직
  schema/
    activity_dto.py           # 요청/응답 DTO
  prompt/
    activity_prompt.py        # 프롬프트 템플릿 정의
  chain/
    activity_chain.py         # LLM 체인 구성
  db/
    session.py                # DB 세션 관리
    models.py                 # ORM 모델
```

---

## Router 설계

Router는 요청 검증과 서비스 호출만 담당한다.

### API 목록

| Method | Path | 기능 |
|------|----|----|
| POST | /activities/recommend | 활동 추천 |
| POST | /summary | 활동 요약 |
| POST | /hobby-card/content | 카드 문구 생성 |

DB 세션은 Depends 패턴으로 주입한다.

```
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## LLM 체인 구조

LLM 호출은 체인으로 고정 구성한다.

```
PromptTemplate → ChatOpenAI → OutputParser
```

모델 설정:

```
model: gpt-4o-mini
temperature: 0.6
```

목적:
- 응답 형태 안정화
- 프롬프트 규칙 강제
- 서비스 코드 단순화

---

## 출력 형식 강제 (Pydantic)

추천 응답은 항상 동일 구조로 반환한다.

```
ActivityAIRecommendResDto
  activities:
    - activityId
    - topic
    - content
    - description
```

장점:
- 프론트 파싱 안정성
- 모델 출력 흔들림 방지

---

# 기능별 동작 흐름

---

## 1. 활동 추천

### Endpoint
POST /activities/recommend

### 처리 과정

1) 과거 활동 조회
- ActivityRecord.memo 조회

2) AI 입력 텍스트 생성
- 과거 활동 목록 문자열 변환

3) LLM 호출
- 취미 조건 기반 추천 생성

4) 결과 반환
- 정확히 3개 활동 반환

### 중복 방지 전략
프롬프트에 과거 활동 전달하여 동일 활동 생성 방지

---

## 2. 활동 요약

### Endpoint
POST /summary

### 처리 과정

1) 최근 7일 기록 조회
2) 시간대 + 활동 메모 조합
3) AI 한 문장 요약 생성
4) 결과 반환

### 데이터 없을 경우
```
아직 최근 활동 기록이 없네요!
```

---

## 3. 취미 카드 문구 생성

### Endpoint
POST /hobby-card/content

### 처리 과정

1) 상위 활동 TOP5 조회
2) 평균 활동 시간 계산
3) 시간대 패턴 분류
4) 카드 문구 생성

### 시간대 분류 규칙

| 시간 | 구간 |
|----|----|
| 0~6 | 새벽 |
| 6~12 | 아침 |
| 12~18 | 오후 |
| 18~24 | 밤 |

---

## DB 모델 역할

| 모델 | 역할 |
|----|----|
| ActivityRecord | 사용자 활동 기록 |
| HobbyActivity | 활동 템플릿 |
| Hobby | 취미 정보 |

---

## 운영 설계 의도

- Spring과 AI 서버 장애 분리
- AI 트래픽 독립 확장
- 프롬프트 수정 시 서버 무중단 적용 가능
- 응답 형식 고정으로 클라이언트 안정성 확보

---

## 최종 구조 요약

```
사용자 요청
    ↓
Spring 인증 처리
    ↓
FastAPI AI 처리
    ↓
OpenAI 호출
    ↓
구조화된 응답 반환
```

# Nginx Blue-Green 배포 전략

본 서비스는 무중단 배포를 위해 **Nginx + Docker 기반 Blue-Green 배포 방식**을 사용한다.  
핵심 목표는 배포 중에도 기존 사용자 요청을 유지하고, 새 버전 검증 후 트래픽을 안전하게 전환하는 것이다.

---

## 1. 전체 구조

```
Client
  ↓
Nginx (80)
  ↓
EC2 Host Port
 ├─ 8080 → Blue Container → Spring Boot(8080)
 └─ 8081 → Green Container → Spring Boot(8080)
```

- Nginx는 항상 하나의 환경(Blue 또는 Green)만 바라본다
- 새로운 버전은 반대쪽 컨테이너에서 먼저 실행된다
- 검증 완료 후 트래픽만 전환한다 (컨테이너 교체 아님)

---

## 2. Nginx 트래픽 전환 방식

### Upstream 구성
```
upstream blue  → localhost:8080
upstream green → localhost:8081
```

### 실제 트래픽 라우팅
```
include /etc/nginx/conf.d/service-env.inc

proxy_pass http://$service_url;
```

`service-env.inc`
```
set $service_url blue;  또는  set $service_url green;
```

👉 즉, **Nginx 재시작 없이 변수 파일만 수정하여 트래픽 전환**

---

## 3. 배포 흐름 (Deploy Pipeline)

### Step 1. 현재 서비스 확인
Nginx가 현재 바라보는 환경을 읽는다.

```
CURRENT = blue → 새 배포 대상 = green
CURRENT = green → 새 배포 대상 = blue
```

---

### Step 2. 새 컨테이너 실행
- 최신 이미지 pull
- 반대 환경 포트로 컨테이너 실행

```
blue 사용 중 → green(8081) 실행
green 사용 중 → blue(8080) 실행
```

---

### Step 3. Health Check 검증
새 서버가 정상 동작하는지 확인한다.

```
GET /health_check
최대 100초 대기
실패 시 롤백 (기존 서비스 유지)
```

---

### Step 4. 트래픽 전환
검증 성공 시 Nginx upstream 변경

```
set $service_url green;
nginx reload
```

✔ 기존 연결 유지  
✔ 새로운 요청만 새 서버로 전달

---

### Step 5. 이전 컨테이너 종료
트래픽이 완전히 전환된 후 이전 버전 제거

```
docker stop old_container
docker rm old_container
```

---

## 4. 포트 매핑 구조

| 계층 | 포트 | 설명 |
|----|----|----|
| Spring Boot | 8080 | 컨테이너 내부 포트 |
| Docker Host | 8080/8081 | Blue/Green 외부 노출 |
| Nginx | 80 | 사용자 접근 포트 |

---

## 5. 실패 시 롤백 전략

Health Check 실패 시:
- Nginx 전환 수행 안함
- 기존 서비스 유지
- 새 컨테이너 로그 출력 후 종료

즉, **배포 실패 = 사용자 영향 없음**

---

## 6. 이 전략의 핵심 장점

- 무중단 배포 (Connection 유지)
- 빠른 롤백 (트래픽 미전환)
- 배포 안정성 확보 (Health Check 기반)
- 서버 재시작 없음 (Nginx reload만 수행)
- DB/세션 영향 없음 (JWT 기반 인증 구조와 궁합 좋음)

---

## 최종 요약

1. 현재 서비스(Blue/Green) 확인
2. 반대 환경에 새 컨테이너 실행
3. Health Check 통과 확인
4. Nginx 변수 변경으로 트래픽 전환
5. 이전 컨테이너 제거

> 핵심은 “서버 교체”가 아니라 **트래픽 포인터만 이동**시키는 배포 방식이다.

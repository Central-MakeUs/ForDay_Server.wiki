# AWS 인프라 구성 아키텍처
<img width="928" height="500" alt="image" src="https://github.com/user-attachments/assets/19b3be19-6e99-4367-8d7f-45c39e12edc6" />

본 서비스는 단일 VPC 내부에서 애플리케이션 실행, 배포 자동화, 스토리지, 캐시, 모니터링을 통합 운영하는 구조로 설계되었다.  
핵심 목표는 **간단한 운영 + 무중단 배포 + 비용 절감 + 확장 가능성 확보**이다.

---

## 1. 전체 흐름

```
사용자
  ↓
Nginx (Reverse Proxy / Blue-Green 라우팅)
  ↓
Spring Boot (Blue / Green 컨테이너)
  ↓
RDS / Redis / S3 / Lambda
```

배포 및 운영 보조 시스템:

```
GitHub → GitHub Actions → EC2 Docker 배포
S3 → Lambda → 이미지 리사이즈
Prometheus → Grafana → 알림(Discord)
```

---

## 2. 네트워크 구조

- 단일 VPC 내부에서 모든 서비스 운영
- EC2 내부에 대부분의 애플리케이션 컴포넌트 배치
- 외부 공개는 Nginx(80포트)만 담당

```
Internet
   ↓
EC2 (Nginx)
   ↓
Docker Containers
```

---

## 3. EC2 내부 구성 (애플리케이션 서버)

EC2 한 대에서 컨테이너 기반으로 서비스 운영

### 실행 컨테이너

| 구성 | 역할 |
|----|----|
| Spring Blue | 현재 운영 버전 |
| Spring Green | 신규 배포 버전 |
| Redis | 캐시 및 세션/데이터 저장 |
| Prometheus | 메트릭 수집 |
| Grafana | 시각화 및 알림 |

### 포트 구조

```
80      → Nginx
8080    → Spring Blue
8081    → Spring Green
6379    → Redis
9090    → Prometheus
3000    → Grafana
```

---

## 4. 무중단 배포 구조 (Blue-Green)

- Nginx가 트래픽 라우팅 담당
- 두 개의 Spring 컨테이너를 번갈아 운영

```
현재 운영: Blue
새 버전 배포: Green 실행
Health Check 성공 시 → Nginx 전환
기존 Blue 종료
```

배포 흐름:

```
GitHub Push
   ↓
GitHub Actions
   ↓
Docker Image Pull (ECR)
   ↓
Green 컨테이너 실행
   ↓
Health Check
   ↓
Nginx 전환
   ↓
Old 컨테이너 종료
```

---

## 5. 데이터 저장소

### RDS (영구 데이터)
- 사용자
- 기록
- 취미
- 관계 데이터

Spring 애플리케이션에서 직접 접근

---

### Redis (인메모리 캐시)
- 좋아요/반응 카운트
- AI 호출 제한
- 사용자 상태 캐싱
- 실시간 데이터 처리

---

### S3 + Lambda (이미지 처리)

```
이미지 업로드
   ↓
S3 temp 저장
   ↓
Lambda 트리거
   ↓
이미지 리사이즈
   ↓
resized 폴더 저장
```

서버는 원본 처리 없이 URL만 사용

---

## 6. 모니터링 시스템

### Prometheus
- Spring Actuator 메트릭 수집
- 서버 리소스 모니터링

### Grafana
- 대시보드 시각화
- 알림 전송 (Discord)

```
Spring → Prometheus → Grafana → 알림
```

---

## 7. 설계 의도

### 1) 단순성
- 단일 EC2에서 대부분 운영
- 관리 포인트 최소화

### 2) 비용 절감
- 관리형 서비스 최소화
- 필요 시 모니터링 제거 가능

### 3) 안정성
- Blue-Green 배포
- Health Check 기반 전환

### 4) 확장 가능성
- Redis/RDS/S3 분리 구조
- 추후 서버 수평 확장 가능

---

## 최종 구조 요약

```
Client
  ↓
Nginx (EC2)
  ↓
Spring Blue/Green (Docker)
  ↓
RDS / Redis
  ↓
S3 / Lambda

모니터링:
Spring → Prometheus → Grafana → Discord
배포:
GitHub → Actions → EC2
```

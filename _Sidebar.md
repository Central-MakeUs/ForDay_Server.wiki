<!-- GitHub Wiki Sidebar (_Sidebar.md) 에 붙여넣기 -->
<h1><a href="./Home">Home</a></h1>

<h2>📚 0. 프로젝트 이해</h2>
<ul>
  <li><a href="./0-프로젝트-이해_서비스-설명">서비스 설명</a></li>
  <li><a href="./0-프로젝트-이해_해결하려는-문제">해결하려는 문제</a></li>
  <li><a href="./0-프로젝트-이해_핵심-기능-요약">핵심 기능 요약</a></li>
  <li><a href="./0-프로젝트-이해_서비스-흐름">서비스 흐름</a></li>
  <li><a href="./0-프로젝트-이해_초기-아이디어-회고">초기 아이디어 회고</a></li>
</ul>

<h2>🏗 1. 아키텍처 설계</h2>
<ul>
  <li><a href="./1-아키텍처_시스템-컨텍스트">시스템 컨텍스트 다이어그램</a></li>
  <li><a href="./1-아키텍처_이미지-업로드-리사이즈">이미지 업로드/리사이즈 설계도</a></li>
  <li><a href="./1-아키텍처_AI-핵심로직">AI 핵심로직</a></li>
  <li><a href="./1-아키텍처_데이터-흐름도">데이터 흐름도</a></li>
</ul>

<h2>⚙️ 2. 기능 구현 기록</h2>

<details>
  <summary>인증/유저</summary>
  <ul>
    <li><a href="./2-기능_인증-유저_소셜-로그인-설계">소셜 로그인 설계</a></li>
    <li><a href="./2-기능_인증-유저_게스트-로그인-설계">게스트 로그인 설계</a></li>
    <li><a href="./2-기능_인증-유저_세션-vs-JWT">세션 vs JWT 선택 이유</a></li>
  </ul>
</details>

<details>
  <summary>기록/피드</summary>
  <ul>
    <li><a href="./2-기능_기록-피드_피드-조회-구조">피드 조회 구조</a></li>
    <li><a href="./2-기능_기록-피드_커서-페이지네이션">커서 페이지네이션</a></li>
    <li><a href="./2-기능_기록-피드_반응-스크랩-구조">반응/스크랩 구조</a></li>
  </ul>
</details>

<details>
  <summary>AI</summary>
  <ul>
    <li><a href="./2-기능_AI_FastAPI-설계">FastAPI 설계</a></li>
<li><a href="./2-기능_AI_FastAPI-연동">FastAPI 연동</a></li>
    <li><a href="./2-기능_AI_사용자-데이터-사용-전략">사용자 데이터 사용 전략</a></li>
  </ul>
</details>

<h2>🗄 3. 데이터베이스 & 성능</h2>
<ul>
  <li><a href="./3-DB-성능_ERD-설계-이유">ERD 설계 이유</a></li>
  <li><a href="./3-DB-성능_인덱스-전략-SQL-튜닝">인덱스 전략 (SQL 튜닝)</a></li>
  <li><a href="./3-DB-성능_쿼리-최적화-기록">쿼리 최적화 기록</a></li>
  <li><a href="./3-DB-성능_N+1-해결-과정">N+1 해결 과정</a></li>
</ul>

<h2>🚀 4. 인프라 & 배포</h2>
<ul>
  <li><a href="./4-인프라_AWS-구성">AWS 구성</a></li>
  <li><a href="./4-인프라_nginx-blue-green-배포">nginx blue-green 배포</a></li>
  <li><a href="./4-인프라_이미지-리사이즈-Lambda">이미지 리사이즈 Lambda</a></li>
  <li><a href="./4-인프라_모니터링-전략">모니터링 전략</a></li>
</ul>

<h2>🧪 5. 테스트 & 품질</h2>
<ul>
  <li><a href="./5-테스트-품질_테스트-전략">테스트 전략</a></li>
  <li><a href="./5-테스트-품질_부하-테스트">부하 테스트</a></li>
</ul>

<h2>🧠 6. 기술 의사결정 로그</h2>
<ul>
  <li><a href="./6-의사결정_Redis-도입-이유">Redis 도입 이유</a></li>
  <li><a href="./6-의사결정_Cursor-pagination-선택-이유">Cursor pagination 선택 이유</a></li>
  <li><a href="./6-의사결정_강제-업데이트-정책">강제 업데이트 정책</a></li>
  <li><a href="./6-의사결정_API-버전-관리-방식">API 버전 관리 방식</a></li>
</ul>

<h2>📈 7. 회고록</h2>

<details>
  <summary>개발 단계별 회고</summary>
  <ul>
    <li><a href="./7-회고_개발단계_0에서-1">0 → 1 만들 때</a></li>
    <li><a href="./7-회고_개발단계_첫-배포">첫 배포 때</a></li>
    <li><a href="./7-회고_개발단계_사용자-발생">사용자 생겼을 때</a></li>
    <li><a href="./7-회고_개발단계_장애-경험">장애 겪었을 때</a></li>
  </ul>
</details>

<details>
  <summary>기술 회고</summary>
  <ul>
    <li><a href="./7-회고_기술_잘한-설계">잘한 설계</a></li>
    <li><a href="./7-회고_기술_잘못한-설계">잘못한 설계</a></li>
    <li><a href="./7-회고_기술_다시-한다면">다시 한다면?</a></li>
  </ul>
</details>

<details>
  <summary>제품 회고</summary>
  <ul>
    <li><a href="./7-회고_제품_기능-과잉">기능 과잉</a></li>
    <li><a href="./7-회고_제품_사용자-행동-분석">사용자 행동 분석</a></li>
    <li><a href="./7-회고_제품_방향-수정">서비스 방향 수정</a></li>
  </ul>
</details>

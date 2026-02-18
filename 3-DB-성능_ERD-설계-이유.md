# ERD 설계 이유 요약
<img width="778" alt="erd" src="https://github.com/user-attachments/assets/aa59c1b5-72de-4348-bc24-fe61bc052313" />

- **app_version**
  - 앱 최소지원/최신버전 및 릴리즈 노트를 서버에서 중앙 관리하려고 분리.
  - 운영 중 “강제 업데이트/권장 업데이트” 같은 정책을 DB로 확장 가능.

- **users**
  - 소셜 로그인 기반이라 `social_type + social_id`를 **고유 식별**로 두어 중복 가입을 방지.
  - `deleted / deleted_at`로 **Soft Delete**를 적용해 데이터 추적/복구/통계에 유리.
  - `last_activity_at`은 게스트/휴면 계정 정리 등 **계정 라이프사이클 관리** 목적.
  - `total_collected_sticker_count`, `hobby_card_count`는 자주 쓰는 합계를 **캐시성 컬럼**으로 둬서 대시보드 성능 확보.

- **friend_relation**
  - 유저-유저 관계(팔로우/차단)를 별도 테이블로 분리해 **확장성** 확보(추후 MUTED, CLOSE_FRIEND 등 추가 가능).
  - 관계 조회가 빈번하므로 단일 테이블로 관리해 쿼리/인덱싱을 단순화.

- **hobby_info**
  - 취미의 “카탈로그(마스터 데이터)”를 분리해 기본 취미/아이콘/설명을 **일관되게 제공**.
  - 사용자 취미(user_hobbies)와 분리해 커스텀 이름/목표 등 개인화 데이터를 깔끔히 분리.

- **user_hobbies**
  - 사용자의 실제 취미 인스턴스(목표/시간/상태/커버)를 저장해 **개인화 + 진행상태 관리**에 집중.
  - `status`로 진행/보관을 관리해 목록/탭 조회를 단순화.
  - `current_sticker_num`은 취미별 누적 기록 수를 캐시해 홈/탭 성능을 확보.

- **user_activities**
  - 한 취미 안에서 반복되는 “세부 활동 단위”를 분리해 기록(activity_records)과 **1:N 구조**를 명확화.
  - `last_recorded_at`로 최근 실행 활동 정렬/추천 UX를 빠르게 구현.
  - `ai_recommended`로 AI 추천 활동을 구분해 추천 품질/성과 분석에 활용.

- **other_activities**
  - 특정 취미에서 사람들이 많이 하는 활동을 취미 카탈로그(hobby_info) 기준으로 묶어
    초기 추천/가이드 데이터를 **운영자가 관리**할 수 있게 분리.

- **activity_records**
  - 유저의 실제 기록(사진/메모/스티커/공개범위)을 별도로 저장해 피드/상세/스티커판 등 핵심 기능을 담당.
  - `visibility`로 공개 범위를 DB 레벨에서 필터링 가능(피드 권한 처리 단순화).
  - `deleted` Soft Delete로 신고/감사/복구 및 통계 유지에 유리.
  - `user_id + user_hobby_id + user_activity_id`를 함께 둬 조회 패턴(취미별, 활동별, 유저별)을 빠르게 지원.

- **activity_record_reactions**
  - 기록과 유저의 상호작용(리액션)을 분리해 **확장 가능한 반응 시스템** 구현.
  - `read_writer`로 “작성자 읽음 여부”를 DB에 저장해 알림/미확인 리스트를 효율적으로 처리.

- **activity_record_reports**
  - 신고는 법적/운영상 추적이 중요하므로 별도 테이블로 분리해 증거/로그를 보존.
  - 신고자/피신고자/대상 기록을 분리 키로 관리해 관리툴/제재 로직 확장에 유리.

- **activity_record_scraps**
  - 스크랩은 관계/리액션과 별개의 “저장(북마크)” 행위라 테이블을 분리해 기능을 독립적으로 확장.
  - `activity_record_id + user_id` 기반 중복 방지(유니크 제약 추가 가능)로 저장 성능/정합성 확보.

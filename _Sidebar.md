## [🏠 말만해 위키](https://github.com/boostcampwm2025/web11-MMH/wiki)

---

## 📁 서비스 기획 및 설계

- [[서비스 기획서]]
- [[인프라 구성 및 배포 아키텍처]]
- [[유저 플로우]]
---

## 📁 기술적 경험

- [[음성 입력부터 의미 보정까지, Presigned URL–STT–Gemini 파이프라인 설계]]
- [[Canvas로 직접 실시간 녹음 파형 그래프 그리기]]
- [[왜 그래프 라이브러리를 쓰지 않았을까: Canvas로 구현한 개인화 지식 그래프]]
- [[CS 답변을 정량화하기 위한 루브릭 기반 AI 채점 설계]]
- [[보로노이 알고리즘으로 구현한 학습 스트릭 시스템]]

---

## 📁 학습 정리

- [[Role Guard + Bearer 토큰 적용 방식]]
- [[API 로그 체계]]
- [[Next.js Request Memoizaion]]
- [[SMTP 란?]]

---

## 📁 ADRs

- [ADR-001: 도메인 전문용어 정확도를 최우선으로 한 STT 장문 인식 파이프라인 채택](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90001) **(Accepted)**
- [ADR-002: 개인화 CS 학습 그래프뷰 구현 방식으로 Canvas 직접 구현 채택](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90002) **(Accepted)**
- [ADR-003 AI 채점 총점(score)을 answer_submissions에 저장한다](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90003) **(Accepted)**
- [ADR‐004 개인화된 스트릭 구현 방법 정리](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90004-%EA%B0%9C%EC%9D%B8%ED%99%94%EB%90%9C-%EC%8A%A4%ED%8A%B8%EB%A6%AD-%EA%B5%AC%ED%98%84-%EB%B0%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%E2%80%90-Ruy) **(Accepted)**
- [ADR‐004 개인화된 스트릭 구현 방법 정리](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90004-%EA%B0%9C%EC%9D%B8%ED%99%94%EB%90%9C-%EC%8A%A4%ED%8A%B8%EB%A6%AD-%EA%B5%AC%ED%98%84-%EB%B0%A9%EB%B2%95-%EC%A0%95%EB%A6%AC-%E2%80%90-Ruy) **(Superseded)**
- [ADR‐006 채점 기능에서 점수 산출 ‐ LLM이 평가 기준대로 분류 서버에서 점수 계산](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90006-%EC%B1%84%EC%A0%90-%EA%B8%B0%EB%8A%A5%EC%97%90%EC%84%9C-%EC%A0%90%EC%88%98-%EC%82%B0%EC%B6%9C-%E2%80%90-LLM%EC%9D%B4-%ED%8F%89%EA%B0%80-%EA%B8%B0%EC%A4%80%EB%8C%80%EB%A1%9C-%EB%B6%84%EB%A5%98---%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C-%EC%A0%90%EC%88%98-%EA%B3%84%EC%82%B0) **(Accepted)**
- [ADR‐007 스트릭 포인트 클러스터링](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90007-%EC%8A%A4%ED%8A%B8%EB%A6%AD-%ED%8F%AC%EC%9D%B8%ED%8A%B8-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%EB%A7%81-%E2%80%90-Ruy) **(Accepted)**
- [ADR‐008 채점 결과 페이지 갱신 방법 ‐ Short Polling](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90008-%EC%B1%84%EC%A0%90-%EA%B2%B0%EA%B3%BC-%ED%8E%98%EC%9D%B4%EC%A7%80-%EA%B0%B1%EC%8B%A0-%EB%B0%A9%EB%B2%95-%E2%80%90-Short-Polling) **(Accepted)**
- [ADR‐009 채점 결과 페이지 short polling 상세 구현 방법](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90009-%EC%B1%84%EC%A0%90-%EA%B2%B0%EA%B3%BC-%ED%8E%98%EC%9D%B4%EC%A7%80-short-polling-%EC%83%81%EC%84%B8-%EA%B5%AC%ED%98%84-%EB%B0%A9%EB%B2%95) **(Accepted)**
- [ADR‐010 그래프뷰-물리엔진-결정-과정](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90010-%EA%B7%B8%EB%9E%98%ED%94%84%EB%B7%B0-%EB%AC%BC%EB%A6%AC%EC%97%94%EC%A7%84-%EA%B2%B0%EC%A0%95-%EA%B3%BC%EC%A0%95-%E2%80%90-Ruy) **(Accepted)**
- [ADR-011 오디오 업로드 비동기화에 따른 PENDING 제출 허용 및 STT 트리거 멱등 처리](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR-011) **(Superseded)**
- [ADR-012 STT 실패 시 Submission 재시도 처리 전략](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90012-STT-%EC%8B%A4%ED%8C%A8-%EC%8B%9C-Submission-%EC%9E%AC%EC%8B%9C%EB%8F%84-%EC%B2%98%EB%A6%AC-%EC%A0%84%EB%9E%B5) **(Accepted)**
- [ADR-014 AI는 핵심 개념(50) + 얼마나 많이(20) + 논리(10) + 얼마나 깊게(20)에 따라 답변을 평가한다.](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90014-AI%EB%8A%94-%ED%95%B5%EC%8B%AC-%EA%B0%9C%EB%85%90(50)---%EC%96%BC%EB%A7%88%EB%82%98-%EB%A7%8E%EC%9D%B4(20)---%EB%85%BC%EB%A6%AC(10)---%EC%96%BC%EB%A7%88%EB%82%98-%EA%B9%8A%EA%B2%8C(20)%EC%97%90-%EB%94%B0%EB%9D%BC-%EB%8B%B5%EB%B3%80%EC%9D%84-%ED%8F%89%EA%B0%80%ED%95%9C%EB%8B%A4.) **(Accepted)**
- [ADR‐015 Sentry를 활용한 프론트엔드 모니터링 도입](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90015-Sentry%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%8F%84%EC%9E%85) **(Accepted)**
- [ADR-016 실시간 오디오 파형 그래프 그리기](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR-016) **(Accepted)**
- [ADR-017 비동기 처리 타임아웃 처리 방식](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90017-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%83%80%EC%9E%84%EC%95%84%EC%9B%83-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D) **(Accepted)**
- [ADR-018 비동기 처리 타임아웃 배치의 실행 주기 결정](https://github.com/boostcampwm2025/web11-MMH/wiki/ADR%E2%80%90018-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%ED%83%80%EC%9E%84%EC%95%84%EC%9B%83-%EB%B0%B0%EC%B9%98%EC%9D%98-%EC%8B%A4%ED%96%89-%EC%A3%BC%EA%B8%B0-%EA%B2%B0%EC%A0%95) **(Accepted)**

---

## 📁 프로토타입 보고서

- [[STT 정확도]]
- [[STT 실시간 스트리밍 인식]]
- [[AI 채점 및 피드백]]
- [[그래프뷰]]
- [[스트릭]]

---

## 📁 피드백

- [[시니어 리뷰어 기획 피드백]]

---

## 📁 발표자료

- [2주차 데모 발표 자료](https://www.canva.com/design/DAG710TOadk/66Tstjy10lEwTnvT4sM-GQ/view?utm_content=DAG710TOadk&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hb82f152714)
- [3주차 데모 발표 자료](https://www.canva.com/design/DAG9yZ1Mr9c/6_S_hBhrufJX-huxY_Z5Qg/view?utm_content=DAG9yZ1Mr9c&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h3e8d4454e5)
- [4주차 데모 발표 자료](https://www.canva.com/design/DAG-cYIas9U/p18pvTAk7Cz2_rmLNkrO4w/edit?utm_content=DAG-cYIas9U&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
- [오픈스테이지 발표 자료](https://www.canva.com/design/DAG-7bB1JSY/DlGRkwZoMpcIMPfZc5MfRA/view?utm_content=DAG-7bB1JSY&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hdd514325af)
- [5주차 데모 발표 자료](https://www.canva.com/design/DAG_Mdeg2XY/kYaiXJAMxXtYh3lc-kka1Q/view?utm_content=DA[…]hare&utm_medium=link2&utm_source=uniquelinks&utlId=he352ad6f90)
- [6주차 데모 발표 자료](https://www.canva.com/design/DAG_xqcm3J0/nwY3MCYLDipcSb6hPfX-DQ/view?utm_content=DAG_xqcm3J0&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hb62888a8ab)

---

## 📁 팀 규칙

- [[주간계획표]]
- [[그라운드룰]]
- [[Git 브랜칭 전략]]
- [[커밋 메시지 컨벤션]]
- [[코드 컨벤션]]

---

## 📁 협업 기록

- [[회의록]]
- [[회고]]
- [FigJam](https://www.figma.com/board/wBqC3phpZgJyHm1siT6hTK/FigJam?node-id=0-1&p=f&t=CUkIpWBMU0g4yRNy-0)
- [Notion](https://www.notion.so/HOME-2c38f02a9667801cabf1fc5f3121283a)

---

## 📁 기타

- [[환경변수 추가하는 방법]]
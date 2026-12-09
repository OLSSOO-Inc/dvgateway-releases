# Web Playground — DVG Apps 로 옮겼습니다

브라우저로 SDK · REST API 를 시험하던 **Web Playground(테스트 페이지)는 게이트웨이 1.4.18.473 에 없앴습니다.**

- 들어 있던 데모 대부분이 이제 **DVG 기능**으로 들어갔습니다.
  - 인사 · 안내 음성, 샘플 재생, 버튼(DTMF) 받기, 간단 IVR, 상담원 연결 → 대시보드 **«SIP › IVR 시나리오»**
  - 문자 · 080 수신거부 → **«통화 › 080 수신거부»**
  - 통화 음성인식 · 요약 → **«통화 기록»** 의 AI 요약
  - 통화 이벤트 보기 → **«개요 › 실시간 관제»**
  - 앱 푸시 → **푸시 알림** 설정
- 전화 · 웹 채팅 **응대 앱**을 만드는 개발사는 공개 저장소 **[OLSSOO-Inc/dvg-apps](https://github.com/OLSSOO-Inc/dvg-apps)** 에서 시작합니다.
  계약서 · 다섯 언어 예제(Python · Node.js · Go · Java · Rust) · 적합성 시험 · 개발사 콘솔 샘플(사용량 · 전화 없이 시험)이 있습니다.
- SDK(TypeScript · Python)로 음성 봇을 직접 만드는 길은 그대로입니다 → [SDK 가이드](../../docs/sdk-guide/README.md)

대시보드에서는 **«연동 › API · 개발자 연동 › 앱 개발 (DVG Apps)»** 탭이 같은 안내를 보여 줍니다.

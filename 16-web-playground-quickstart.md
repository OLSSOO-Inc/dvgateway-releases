# 16. Web Playground — DVG Apps 로 옮겼습니다

브라우저로 SDK · REST API 를 시험하던 **Web Playground(테스트 페이지 · `web-playground.zip`)는 게이트웨이 1.4.18.473 에 없앴습니다.**
릴리즈 애셋 `web-playground.zip` · `dvgateway-playground-update.sh` 도 더 나오지 않습니다.

## 들어 있던 데모는 어디로 갔나

| 예전 데모 | 지금 |
|---|---|
| 인사 · 안내 음성(TTS) · 샘플 재생 · 버튼(DTMF) 받기 · 간단 IVR · 상담원 연결 | 대시보드 **«SIP › IVR 시나리오»** — 화면에서 그리고 게시 |
| 문자 · 080 수신거부 | **«통화 › 080 수신거부»** |
| 통화 음성인식(STT) · 통화 끝 요약 | **«통화 기록»** 의 AI 요약 |
| 통화 이벤트 실시간 보기 | **«개요 › 실시간 관제»** |
| 앱 푸시 보내 보기 | 푸시 알림 설정 · [18. 앱 푸시](18-app-push-notifications.md) |
| 웜 트랜스퍼 · 통화 이벤트 받기 | SDK 그대로 — 이 가이드의 다른 장 |

## 응대 앱을 만드는 개발사라면

공개 저장소 **[OLSSOO-Inc/dvg-apps](https://github.com/OLSSOO-Inc/dvg-apps)** 에서 시작하십시오.

- [시작하기](https://github.com/OLSSOO-Inc/dvg-apps/blob/main/docs/getting-started.md) · [음성 연결 계약](https://github.com/OLSSOO-Inc/dvg-apps/blob/main/docs/voice-relay-v1.md) · [앱 만들기](https://github.com/OLSSOO-Inc/dvg-apps/blob/main/docs/build-your-app.md)
- [예제 — Python · Node.js · Go · Java · Rust](https://github.com/OLSSOO-Inc/dvg-apps/tree/main/examples) · [챗봇 연결](https://github.com/OLSSOO-Inc/dvg-apps/blob/main/docs/chatbot-bridge.md)
- [개발사 콘솔 샘플 — 사용량 · 전화 없이 시험](https://github.com/OLSSOO-Inc/dvg-apps/tree/main/console)

대시보드에서는 **«연동 › API · 개발자 연동 › 앱 개발 (DVG Apps)»** 탭이 같은 안내와 운영사가 할 일(앱 등록 · 키 발급 · 회사에 설치 · 시험)을 보여 줍니다.

## 이미 테스트 페이지를 깔아 둔 서버

`/usr/share/dvgateway/playground/` 가 있는 서버는 그 폴더를 지우지 않고 `/playground/` 로 계속 열립니다(대시보드에는 링크가 없습니다).
업데이트가 그 폴더를 고치지 않으므로 오래된 화면입니다 — 쓰지 않으면 관리자가 지워도 됩니다.

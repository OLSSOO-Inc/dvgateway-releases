# 회사별 통화 웹훅 — 전화가 울리는 순간 내 서버로

> **SDK 불필요.** 게이트웨이 1.4.18.958 부터. 밖에서 온 전화가 **울릴 때 · 받았을 때 · 끝났을 때** 회사마다 정한 주소로 JSON 을 보냅니다.
> 통화가 끝난 뒤 기록 한 건만 필요하면 [통화 기록 웹훅](09-hooks-webhook.md)을 쓰세요. 두 기능은 따로 켭니다.

## 켜기

대시보드 **연동 › API · 개발자 연동 › 이벤트 내보내기 › 회사별 통화 웹훅** 에서 회사를 고르고 «설정» 을 누릅니다. 기본은 꺼짐입니다.
받을 주소와 서명 비밀값(공백 없이 8~200자)이 있어야 켤 수 있습니다.

API 로도 됩니다. 테넌트 로그인은 자기 회사만, 관리자는 `?tenantId=` 가 필요합니다. 모바일 토큰으로는 쓸 수 없습니다.

| 요청 | 하는 일 |
|---|---|
| `GET /api/v1/events/export/call-webhook` | 설정(비밀값 · 주소 경로는 보이지 않음) · 보낸 기록 · 본문 예시 |
| `PUT /api/v1/events/export/call-webhook` | `{enabled?, url?, secret?, events?}` — 보낸 칸만 바꿉니다 |
| `POST /api/v1/events/export/call-webhook/test` | `{url?, secret?}` — 예시(`call.test`)를 지금 한 번 보냅니다 |

## 이벤트

| 이벤트 | 언제 | 다시 보내나 |
|---|---|---|
| `call.ringing` | 내선이 울리기 시작할 때. 함께 울리는 내선은 0.25초쯤 모아 한 번에. 나중에 다른 내선이 울리면 그 내선만 새 이벤트로 | 아니요 |
| `call.answered` | 사람이 받았을 때. 다른 사람에게 돌려주면 받을 때마다 한 번씩 | 아니요 |
| `call.ended` | 끝났을 때 | 실패하면 30초 · 2분 · 10분 · 30분 · 1시간 뒤(모두 6번) |

내선끼리 건 전화와 밖으로 건 전화는 보내지 않습니다.

```json
{
  "id": "9f2c0b7d5a3e4c1f8d6b2a907e51c3f4",
  "event": "call.answered",
  "occurredAt": "2026-12-26T03:00:07Z",
  "tenantId": "0123456789abcdef",
  "serverId": "dvg-sample",
  "linkedId": "1796800000.101",
  "direction": "inbound",
  "caller": "01000000000",
  "callerName": null,
  "did": "07000000000",
  "extensions": ["1001", "1002"],
  "answeredBy": "1002",
  "via": { "type": "ring_group", "number": "2000", "name": "상담팀" },
  "startedAt": "2026-12-26T03:00:00Z",
  "answeredAt": "2026-12-26T03:00:07Z",
  "durationSec": null,
  "talkSec": null,
  "disposition": null
}
```

- 모르는 값은 키를 빼지 않고 `null` 로 옵니다. 새 키가 더 생길 수 있으니 모르는 키는 무시하세요.
- `extensions` 는 **실제로 울린 내선**입니다. 전화기가 꺼진 구성원은 들어가지 않습니다. 등록된 번호 그대로라 앱 «CRM 연결» 주소의 `{ext}` 와 비교할 수 있습니다.
- `answeredBy` 는 받은 내선입니다. 휴대폰 착신전환이나 바깥 번호가 받으면 `null` 입니다.
- `via.type` 은 `ring_group` · `queue` 입니다. 바로 내선으로 온 전화면 `via` 가 `null` 입니다. 번호와 이름은 모르면 `null` 입니다.
- `durationSec` 은 들어와서 끝날 때까지, `talkSec` 은 처음 받은 뒤부터 끝날 때까지입니다.
- `disposition` 은 `call.ended` 에만 옵니다: `answered`(사람이 받음) · `missed`(울리다 끊김) · `abandoned`(대기열에서 끊음) · `ivr_hangup`(안내 중 끊음) · `voicemail` · `ai`(AI 응대로 끝남) · `early_hangup`(들어오자마자 끊김). 모르면 `null` 입니다.

## 서명 확인

`X-DVG-Call-Signature: t=<보낸 시각(초)>,v1=<서명>` 머리말이 옵니다. 서명은 `HMAC-SHA256(비밀값, "<t>.<본문 원문>")` 의 16진수입니다.
시각이 서명에 들어 있으므로, **오래된 `t` 를 거절하면** 가로챈 요청을 다시 보내도 통하지 않습니다. 다시 보낼 때는 `t` 가 새로 찍힙니다.

```js
const crypto = require('crypto');

// rawBody 는 JSON 으로 풀기 전의 원문(Buffer)
function verify(rawBody, header, secret, maxAgeSec = 300) {
  const m = /^t=(\d+),v1=([0-9a-f]{64})$/.exec(header || '');
  if (!m || Math.abs(Date.now() / 1000 - Number(m[1])) > maxAgeSec) return false;
  const want = crypto.createHmac('sha256', secret).update(m[1] + '.').update(rawBody).digest();
  return crypto.timingSafeEqual(want, Buffer.from(m[2], 'hex'));
}
```

## 받는 서버가 지킬 것

- **5초 안에 2xx** 로 답하세요. 오래 걸리는 일은 답한 뒤에 하세요. 느린 서버 때문에 벨이나 통화가 늦어지지는 않지만, 15초 넘게 밀린 `call.ringing` · `call.answered` 는 버립니다.
- 3xx 는 따라가지 않습니다. 4xx(408 · 429 제외)는 거절로 보고 다시 보내지 않습니다.
- 같은 `id` 가 두 번 올 수 있습니다(답이 늦게 도착한 경우). `id` 로 중복을 거르세요.
- 한 통화 안의 순서는 지키지만, 다시 보낸 `call.ended` 는 늦게 올 수 있습니다. `occurredAt` 을 보세요.
- 게이트웨이를 다시 시작할 때 진행 중이던 전화는 이벤트가 빠질 수 있습니다. 빠진 기록은 `GET /api/v1/cdr` 로 채우세요.

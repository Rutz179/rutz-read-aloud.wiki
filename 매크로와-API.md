# 매크로와 API

월드가 준비되면 `game.rutzReadAloud`를 씁니다. 모두 이 컴퓨터에서만 소리가 납니다.

| 호출 | |
|---|---|
| `say(text, { now, voice, speed, pitch })` | 기다리는 줄 뒤에 `text`를 읽습니다. `now: true`면 기다리는 줄을 멈추고 바로 읽습니다. `voice`: 브라우저 목소리(`voiceFor`에서 얻음). `speed`는 읽는 속도에 곱합니다. `pitch` 0.1~2. 읽어 주기가 꺼져 있어도 읽습니다. |
| `stop()` | 읽기를 멈추고 기다리는 줄을 비웁니다. |
| `open()` | [목소리 창](목소리)을 엽니다. |
| `lineOf(message)` | 채팅 메시지를 어떻게 읽을지: `{ key, speaker, text }`, 읽지 않는 메시지면 `null`. |
| `voiceFor(key, text)` | 화자 키(`"a:<액터 id>"`, `"n:<이름>"`, `"u:<유저 id>"`)의 목소리와 높낮이: `{ voice, pitch }`. |

예시 — 내 캐릭터 목소리로 한 줄 읽기:
```js
const api = game.rutzReadAloud;
const actor = game.user.character;
const { voice, pitch } = api.voiceFor(`a:${actor.id}`, "준비됐어요.");
api.say("준비됐어요.", { voice, pitch });
```

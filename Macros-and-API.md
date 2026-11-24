# Macros & API

Once the world is ready, use `game.rutzReadAloud`. Everything speaks on this computer only.

| Call | |
|---|---|
| `say(text, { now, voice, speed, pitch })` | Reads `text` after the lines already waiting. `now: true` stops them and reads it at once. `voice`: a browser voice (from `voiceFor`); `speed` multiplies the reading speed; `pitch` 0.1–2. Works even while reading is off. |
| `stop()` | Stops reading and drops the waiting lines. |
| `open()` | Opens the [voice window](Voices). |
| `lineOf(message)` | What a chat message would be read as: `{ key, speaker, text }`, or `null` when it isn't read. |
| `voiceFor(key, text)` | The voice and pitch for a speaker key (`"a:<actor id>"`, `"n:<name>"` or `"u:<user id>"`): `{ voice, pitch }`. |

Example — read a line in a character's voice:
```js
const api = game.rutzReadAloud;
const actor = game.user.character;
const { voice, pitch } = api.voiceFor(`a:${actor.id}`, "Ready when you are.");
api.say("Ready when you are.", { voice, pitch });
```

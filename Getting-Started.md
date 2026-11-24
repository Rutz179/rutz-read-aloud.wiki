# Getting started

## Install
1. Foundry → **Add-on Modules** → **Install Module**.
2. Paste the manifest URL and install:
   ```
   https://github.com/Rutz179/rutz-read-aloud/releases/latest/download/module.json
   ```
3. In your world → **Manage Modules** → enable **Rutz's Read Aloud**.

Requirements: Foundry VTT v13–v14, any game system.
- A browser that can speak text (it uses the browser's built-in speech). Which voices you get depends on the browser and the computer.
- For natural voices (marked ✦), open Foundry in **Microsoft Edge**.
- The interface follows Foundry's language (English or Korean).

## Turning it on
Every player does this for themselves. It's off by default.
- *Configure Settings → Rutz's Read Aloud → Read chat aloud → **On/off, voice, speed*** → tick **Read aloud**.
- Or press **Alt+T** (on/off).

The on/off switch follows your Foundry user to any computer; the voice choices stay on this computer.

Right after the page loads, browsers don't let a page speak until you click it once. If a line arrives before that, you'll see *Read aloud: click the page once to start.* — click anywhere and it goes on.

## What is read
- Lines typed in chat: in-character talk, emotes, out-of-character lines and whispers to you.
- Who is speaking is said before the line when the speaker changes (a setting).
- Foundry codes are left out (a link to *Moonstone* is read as "Moonstone"); web addresses are read as "link".
- With the Polyglot module, a line in a language your character doesn't know is read as "words you don't understand".

Not read:
- rolls, and cards the game system posts (spells, actions, items, damage),
- messages with a flavor line, and notices from modules,
- lines starting with `((` or `//`,
- your own lines (unless you turn that on), and anything you can't see.

Next: [Voices](Voices)

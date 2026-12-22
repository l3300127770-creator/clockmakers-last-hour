[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/l3300127770-creator/clockmakers-last-hour/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/l3300127770-creator/clockmakers-last-hour/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

# The Clockmaker's Last Hour

A one-room escape-room game. You wake in the clockmaker's workshop, where every clock stopped at the same minute — and the door is barred by three locks. Search the room, collect what the clockmaker left behind, and work out what each lock is really asking for. Everything you need is in plain sight; the room just isn't saying it out loud.

Entered in the make.fun bounty: [best-escape-room-game-20261221-1600](https://make.fun/bounty/best-escape-room-game-20261221-1600)

## How to play

Open `game/index.html` in a desktop browser — no server, build step, or network connection needed. It runs fully offline.

- **Click** hotspots in the room to examine, open, and use objects.
- **1–6** — select an item from your inventory.
- **H** — ask for a hint (limited; use them wisely).
- **M** — mute / unmute sound.
- **R** — restart the game.
- **Esc** — close the current panel.

## The three locks

The door opens only when all three locks are released:

1. **The keypad** — a four-digit code. The room remembers the hour it stopped; read the clocks.
2. **The dial** — a mechanism that wants to be set, not forced. Something in the room shows you how.
3. **The brass keyhole** — the key sleeps inside the tall clock, and the clock only wakes once its missing piece is returned.

Along the way you'll find tools, a torn note, and a few things that look like decoration until they aren't. Exact codes and solutions are left for you to discover — hints are there if you get stuck.

## Tech

- Canvas 2D, drawn entirely in code — no image, audio, or font assets.
- A single self-contained `game/index.html`; no libraries and no network requests.
- Sound is synthesised in the browser; press **M** to mute.

## License

MIT — see [LICENSE](LICENSE).

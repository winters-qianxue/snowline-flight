# Snowline Flight

A tiny original browser flight game made for the make.fun competition
**“Make the best flight game”** (opens 2026-12-19 20:00 CST, $100 prize pool,
50 paid places). Prepared in advance — not yet submitted.

One small plane, one snowy night. Dodge grumpy storm clouds and spinning
ice shards, gather stars, and see how far the wind lets you go.

## Play

Open `index.html` in any modern browser. It is a single self-contained file:
no build step, no external assets, no network — it works fully offline.

## Controls

| Input | Action |
|---|---|
| ↑ ↓ ← → or WASD | Steer |
| Mouse / touch drag | Steer toward your finger or cursor |
| Shift (hold), or hold the on-screen BOOST button | Boost (drains the boost meter) |
| P | Pause / resume |
| M or the Sound button | Mute / unmute |
| Space / Enter | Start or restart from the menu |

## Scoring

- Surviving earns points continuously; boosting earns faster.
- Each star: **+25** and a little boost refill.
- Passing an obstacle: **+6**; a near miss: **+10** extra (“close +10”).
- Best score is saved locally in the browser (`localStorage`).
- The wind picks up as you fly: obstacles arrive faster and denser.

## Submission description (ready to paste)

> **Snowline Flight** — a cozy one-button-feel flight game in a single HTML
> file. Pilot a little propeller plane through a snowy night, dodge storm
> clouds with lightning and spinning ice shards, and collect stars to keep
> your boost alive. Keyboard (arrows/WASD + Shift boost) and touch-drag
> controls, procedurally drawn canvas art (no image assets), WebAudio sound
> effects with mute, pause, near-miss bonuses, rising difficulty, and a
> locally saved best score. Works completely offline.

## Notes

- All art is drawn with canvas paths at runtime; all sound is synthesized
  with WebAudio. Nothing is copied from existing games.
- No accounts, wallets, or payments are involved in the game itself.

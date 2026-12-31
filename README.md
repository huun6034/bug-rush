# Bug Rush

A 60-second tap-the-bugs mini game built for the **Cloud9 x JetBrains Hackathon 2026 — Category 3: Event Mini Game**. Designed for a busy event booth: walk up, tap START, play one full round in a minute, hand it to the next person. No tutorial needed.

## How to play

- 🐛 **Bug** — tap it: **+10 points**
- ⭐ **Golden bug** — smaller, faster to escape: **+50 points**
- 💣 **Bomb** — never tap it: **-30 points** and your combo resets
- **Combo multiplier** — consecutive catches without a miss raise your multiplier: ×2 at 6 streak, ×3 at 12, ×4 at 20
- Every bug has a shrinking ring showing how long before it escapes. An escaped bug breaks your combo.
- The last 10 seconds are **Frenzy Time**: bugs spawn faster and crowd the screen.
- 60 seconds per round. Final screen shows your score, rank, catches, best streak, escapes, and your all-time best.

## Run it

No build step, no dependencies, works offline.

- **Simplest:** open `index.html` in any modern browser (desktop or mobile).
- **Local server (optional):** `python3 -m http.server 8000` in this folder, then visit `http://localhost:8000`.
- **Booth setup:** open it full-screen on a tablet/laptop/phone. Space bar also starts a round. Sound can be muted with the speaker button (bottom right).

## Tech

- Single self-contained `index.html`: HTML5 Canvas rendering, Pointer Events for unified mouse/touch input, WebAudio-synthesized sound effects (no audio files), `localStorage` for the best score.
- All artwork is drawn in code (original vector-style bugs, bombs, sky, hills) — no external assets, no third-party IP.
- Long-session stability: capped particle count, device-pixel-ratio capped at 2, timer pauses safely when the tab is hidden, one-tap clean reset between rounds.

## JetBrains tools used

**IntelliJ IDEA Community Edition 2025.2.4** (free) was used for the final development pass: the full game file was formatted with IDEA's built-in formatter (`idea.sh format` with a project code-style settings file), a keyboard mute toggle (M key) was added during that pass, and the JavaScript was re-validated afterwards. Evidence screenshot: `jetbrains-idea-screenshot.png` in this repository.

## License

MIT — see [LICENSE](LICENSE).

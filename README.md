# Granite & Pine: Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/cafor01/granite-pine-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/cafor01/granite-pine-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

An original, single-player top-down curling game for the desktop browser. Two fictional clubs —
**Granite** (teal handles) and **Pine** (amber handles) — meet on a pebbled sheet for 4, 6 or 10
ends (plus extra ends when tied). You throw for your chosen club against an AI skip at Club,
Provincial or World difficulty.

The whole game is one self-contained file, `game/index.html` (pure Canvas 2D + vanilla JavaScript,
no libraries, no external requests, no audio files). Everything visible — sheet, house, stones,
brushes, scoreboard, setup card, help and overlays — is drawn in canvas at a logical 1280x800 and
scaled to fit the window while preserving the 16:10 aspect ratio.

## Screenshots

| File | Scene | What it shows |
| --- | --- | --- |
| `screenshots/1-cover.jpg` | `?scene=1` | Cover: End 6 of 10, a Granite stone mid-sheet with a swept trail and two brushes, house stones of both clubs, full panel. |
| `screenshots/2-aim.jpg` | `?scene=2` | Aiming: dashed predicted path simulated with the current spin and weight, power meter part-charged, spin at +1.5 in. |
| `screenshots/3-house.jpg` | `?scene=3` | House battle: a crowded house, the last stone sliding toward the button, "Granite lying 2" preview. |
| `screenshots/4-scoring.jpg` | `?scene=4` | End scoring: scoring stones ringed and numbered 1-3, updated table, hammer to Pine for End 9. |

The `?scene=1..4` query parameter only presets a deterministic, static state; live play and scenes
share the same simulation and rendering code. Without a query parameter the game opens on the
match setup card.

## Controls

| Input | Action |
| --- | --- |
| Mouse over the sheet | Aim. The solid ray shows the angle; the dashed line previews the path with the current spin and weight, ending in a reticle. |
| Hold left mouse button or Space (while aiming) | Charge the power meter. It fills to 100, then ping-pongs down and up while held. Release to deliver. Moving the mouse while charging still adjusts the aim. |
| Hold left mouse button or Space (while your stone slides) | Sweep. Sweeping lowers friction (more carry) and reduces curl; two brushes, bristle particles and a swept trail appear in front of and behind the stone. |
| A / D or Left / Right | Set spin (curl) from -2 (out) to +2 (in) in quarter steps. Spin is applied in the direction of rotation and bites harder as the stone slows. |
| P | Pause / resume. |
| R | Restart the match immediately (no confirmation) with the same settings. |
| H | Help overlay (also available from the panel's Help button). |
| M | Mute / unmute synthesized sound (also the Sound button). |
| Enter / Space / click | Start the match from setup; advance the end-scoring card; rematch from the winner banner. |
| N | From the winner banner, return to match setup. |
| Setup card | Click a segment or card, or use Up/Down to pick a row, Left/Right to change it, Enter to start. |

The **New Match** button always returns to the match setup overlay. Sound is synthesized with
WebAudio (clicks, release whoosh, sweeping noise, stone collisions, chimes) and is only unlocked
after the first interaction; no audio files are used.

## Rules implemented

- **Teams and ends.** Each end is 8 stones per team, thrown alternately. The team without the
  hammer throws first; the hammer throws last (stone 16). Ends are numbered 1..N with extra ends
  labelled X1, X2, ...
- **Hammer.** The scoring team loses the hammer for the next end (so if the non-hammer team steals,
  the hammer stays where it was). A blank end keeps the hammer. The panel's HAMMER card always
  shows the team that throws last, with a hammer icon; after an end it already shows the next end's
  hammer.
- **Free guard zone (five-rock rule).** On the first 5 delivered stones of an end, an opponent
  stone in the free guard zone (between the tee line and the far hog line, and outside the house
  under the same touching definition used for scoring) cannot be removed. If a delivery knocks
  such a guard out of play, the sheet is restored to its pre-shot state, the delivered stone is
  removed, and the toast "Guard protected — stone restored" appears. From the sixth delivery on,
  guards are not protected.
- **Hog line.** A delivered stone that stops short of fully crossing the far hog line (its centre
  is not past the line by one stone radius) without having hit another stone is hogged and removed
  ("Hogged — removed"). A stone that hit another stone is not hogged.
- **Out of play.** A stone is out once its centre crosses a side line or the back line. The panel's
  lying preview and the final score only count stones in play.
- **Scoring.** `SHEET.houseR` (94 px) is the visual outer 12-foot ring radius; a stone counts as
  in the house when it lies within or touches that ring, i.e. its centre is at most
  `houseR + STONE_R` (114 px) from the button. The team with the closest stone to the button
  scores one point for each of its stones that is closer than the opponent's closest stone.
  Ordering is deterministic (distance, then team, then stone id) and opposing stones within
  0.5 px of the opponent's closest distance do not count, so a tied closest pair scores nothing
  (blank end) and the free guard zone uses the same "not in the house" boundary.
- **End card.** After stone 16 the end-complete card shows the result, lists the scoring stones
  with their distances, explains the hammer change ("Hammer moves to Pine for End 9" or "Blank
  end — hammer stays with Granite") and advances to the next end or the final result. On the sheet
  the scoring stones are re-lit, ringed and numbered in order.
- **Match end.** After the scheduled ends, a winner banner shows the final score. If the totals are
  tied, an extra end is played; extra ends repeat until the tie is broken. Rematch or change setup
  from the banner.
- **Lying preview.** While a shot is in motion the bottom pill and turn banner show which team is
  lying and how many stones count; the moving delivered stone only counts once it comes to rest.

## Delivery and physics

- The sheet is 360 px wide between the side lines; the hack/delivery origin sits at the bottom, the
  house (12-foot ring, 8-foot, 4-foot and button) at the top. Tee line, far and near hog lines,
  back line, centre line and hack are drawn on a pre-rendered ice texture with pebble speckle,
  scratches and sheen.
- Stones accelerate from `112 + 3.15 * power` px/s. Friction decelerates every stone at 74 px/s²;
  lateral curl acceleration is `spin * 4.8 * f(speed)`, where `f` grows as the stone slows (clamped
  between 0.28x and 2.0x). Sweeping removes 24% of friction and 35% of curl; the net effect is
  longer, straighter carry.
- Stone-stone collisions are equal-mass elastic impulses with restitution 0.92, positional
  separation, and rotational markers that spin with the stone's angular velocity.
- Rest detection (speed below a threshold with zero velocity) ends the shot. Physics runs at a
  fixed 1/120 s step so results are independent of frame rate.
- The dashed aiming path, the AI's shot search and the AI's sweeping controller all use the same
  pure forward simulation as the live physics.

## AI skip

- Shot choice reads the house: with the house empty, the non-hammer AI opens with a centre guard
  and otherwise draws to the button. The AI is lying only when its closest house stone is closer
  than the opponent's closest: then it draws for another counter (taking out a close, unprotected
  opponent late). When the opponent's closest stone is closer, it takes out that shot stone, or
  draws around a protected guard. The target point is chosen near the button with clearance from
  existing stones.
- A brute-force search over aim angle, power and spin finds the delivery that stops on the target
  (draw/guard) or passes through the opponent stone at the desired impact speed (takeout). Takeout
  weight, control weight and draw weight therefore follow from the shot selected.
- Execution adds Gaussian aim and weight error scaled by difficulty (Club: 0.024 rad / 4.6 power;
  Provincial: 0.013 / 2.8; World: 0.0065 / 1.5) on top of target jitter. The AI aims for a visible
  beat, charges with a short weight build-up, then delivers.
- While its stone slides, the AI sweeps when its projected stopping point falls short of the target,
  and lets the stone run once it is on line and through the house.

## Panel and interface

- Right-hand panel: original crest emblem and title, END x/y card with live/complete/final status,
  HAMMER card (label, hammer icon, team colour dot and team name), per-end score table with running
  totals and big total tiles, stones-remaining dots for both teams, current-turn banner with
  contextual hints, power / spin / sweep meters, control key reference, and canvas-drawn New Match,
  Help and Sound buttons.
- Left rink margins: club crest, sheet chip (difficulty and ends), weight guide with the current
  weight highlighted, and a live ×1.5 house camera inset that magnifies the button area.
- Toasts appear at the top of the sheet for "Takeout!", "Guard protected — stone restored",
  "Hogged — removed", end results, hammer changes and the coin toss. The winner and end cards
  appear on the sheet; events are also mirrored to the screen-reader status line.

## Files

- `main.ts` — hand-in program (copied from the kit starter; only its header comment differs). It
  copies `game/` and `screenshots/` to the output directory and writes `dossier.json`.
- `game/index.html` — the entire game: markup, CSS and roughly 2,500 lines of organized, sectioned
  JavaScript.
- `vendor/makefun-game.ts` — the kit's dossier builder, byte-for-byte unchanged.
- `serve.ts` — the kit's small local static server.
- `LICENSE` — the kit's MIT license.
- `screenshots/` — the four headless-Chrome renders described above.
- `shots.json` — the screenshot list and scene queries.

## Running locally

Serve `game/` with `node serve.ts` and open `index.html`, or open `game/index.html` directly in a
desktop browser. Add `?scene=1` (or 2, 3, 4) to jump to a deterministic screenshot state. Add
`?autostart=1&seed=123` to skip the setup card with a fixed seed.

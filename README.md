# Dawnlight Angler

A tiny, original fishing game that lives in a single HTML file.
No libraries, no images, no fonts, no network requests — just open
`game/index.html` in a desktop browser (Chrome works great) and play,
online or offline.

You are an angler on a wooden pier over a mountain lake. The scene opens
mid-cast: your bobber is already in the water and a fish is circling it.
Read the dip, strike at the right moment, then work the line tension to
land your catch.

## How to play

| Step | Controls |
| --- | --- |
| Aim | Move the **mouse** — the dotted arc previews your cast |
| Cast | **Hold** mouse button or **Space** to charge power, **release** to cast. Farther casts meet bigger fish |
| Wait | Watch the bobber. Small nibble ripples mean a fish is close |
| Hook | When the bobber plunges and **STRIKE!** appears, **click** or press **Space** immediately |
| Fight | **Hold** to reel in, **release** when the fish surges. Keep line tension inside the green zone: too tight snaps the line, too slack shakes the hook free |
| Lean | During the fight the fish pulls left or right — lean the rod the other way with the **mouse** or **← / →** arrow keys to calm the tension |
| Reel in early | Click while waiting to pull your line back and cast again |

Every catch shows a settlement card with the species, weight, rarity,
score and coins earned, and is recorded in the fish codex and the
recent-catches log.

## What's in the lake

- **8 fish species** — Sun Perch, Bluegill, Rainbow Trout, Largemouth
  Bass, Moon Catfish, Ember Salmon, Golden Koi and the legendary
  Crystal Sturgeon — each with its own rarity (Common → Legendary),
  weight range, swim speed and fight strength.
- **3 fishing spots / times of day**, switchable any time from the
  top-right panel. Each changes the whole scene palette and the odds:
  - **Misty Cove** (dawn) — trout and Ember Salmon run here
  - **Pine Pier** (midday) — bass and bluegill country
  - **Moonlit Dock** (night) — catfish, Golden Koi and legends wake up
- **Tackle shop** — spend coins from your catches on three upgrades
  (5 levels each):
  - **Rod** — longer, stronger casts
  - **Bait** — fish bite sooner, the strike window widens, and rarer
    fish get slightly more likely
  - **Reel** — faster reeling and a wider tension safe-zone
- **Codex & scoreboard** — track species discovered, catch counts, best
  weights, total score and coins.

## Technical notes

- Single file: `game/index.html` (HTML + CSS + vanilla JavaScript).
- All artwork is drawn procedurally on a `<canvas>` — sky, mountains,
  pine ridge, sparkling lake, pier, angler, rod and line, and an animated
  underwater fish school. The only SVG is the catch-card fish portrait,
  generated inline.
- The scene is authored at 1280×720 and letterboxes to fit any window.
- Game flow: `ready → charging → casting → waiting → bite → fighting →
  caught`, with one update function per state and clearly separated
  data / simulation / rendering / UI sections in the source.

## License

MIT — see `LICENSE`.

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/tangsai1993/dawnlight-angler/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/tangsai1993/dawnlight-angler/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

Built for the [make.fun "Make the best fishing game" bounty](https://make.fun/bounty/best-fishing-game-20261213-1200).

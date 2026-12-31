# How the players learn

The computer players are not scripted. Each one keeps a table of **what has worked for it** — which serve to which
corner, cross-court or down the line, when to come in, how to pass a player at the net — and that table is filled in
by playing. This page is the record of that learning. It is rebuilt by `tools/train.js` every time the players train
(a GitHub Action runs it daily), so the numbers below are the current ones.

## The result

<picture><source media="(prefers-color-scheme: dark)" srcset="learning-dark.svg"><img src="learning-light.svg" alt="Learning curve: share of points trained players win against untrained twins, by rounds of self-play"></picture>

After **192 rounds** of self-play (1,281,583 points), a trained player wins **55.5% of points** and
**83.3% of sets** against an untrained copy of itself — same serve, same speed, same strokes, only the decisions
differ. Before any training the same measurement gave 50.9% (50% is the expected value; the rest is noise in
a sample of 2,505 points).

<picture><source media="(prefers-color-scheme: dark)" srcset="players-dark.svg"><img src="players-light.svg" alt="Share of points each trained player wins against its untrained twin"></picture>

| Date | Rounds | Points played in training | Points won vs untrained twin | Sets won | Points in the sample |
|---|---|---|---|---|---|
| 2026-11-15 | 0 | 0 | 50.9% | 59.6% | 2,505 |
| 2026-11-15 | 1 | 6,343 | 54.1% | 76.9% | 2,211 |
| 2026-11-15 | 2 | 12,693 | 55.5% | 84.6% | 2,295 |
| 2026-11-15 | 3 | 19,332 | 57.3% | 82.7% | 2,080 |
| 2026-11-15 | 4 | 25,832 | 55.6% | 80.8% | 2,188 |
| 2026-11-15 | 5 | 32,077 | 57.2% | 84.6% | 1,993 |
| 2026-11-15 | 6 | 38,094 | 57.4% | 84.6% | 2,011 |
| 2026-11-15 | 7 | 44,630 | 56.3% | 80.8% | 2,189 |
| 2026-11-15 | 8 | 50,983 | 57.9% | 86.5% | 2,008 |
| 2026-11-15 | 12 | 75,965 | 55.8% | 75.6% | 3,251 |
| 2026-11-17 | 16 | 103,241 | 54.3% | 75.6% | 3,562 |
| 2026-11-18 | 20 | 129,884 | 53.5% | 71.8% | 3,381 |
| 2026-11-18 | 24 | 156,630 | 53.6% | 71.8% | 3,430 |
| 2026-11-20 | 28 | 182,927 | 55.2% | 82.1% | 3,177 |
| 2026-11-20 | 32 | 209,056 | 53.4% | 73.1% | 3,448 |
| 2026-11-21 | 36 | 236,093 | 54.1% | 76.9% | 3,350 |
| 2026-11-22 | 40 | 263,490 | 55% | 76.9% | 3,286 |
| 2026-11-24 | 44 | 290,890 | 54.2% | 80.8% | 3,601 |
| 2026-11-25 | 48 | 317,206 | 53.5% | 69.2% | 3,477 |
| 2026-11-26 | 52 | 343,911 | 52.6% | 66.7% | 3,614 |
| 2026-11-27 | 56 | 371,145 | 53% | 69.2% | 3,410 |
| 2026-11-28 | 60 | 397,420 | 54.3% | 80.8% | 3,529 |
| 2026-11-28 | 64 | 424,799 | 53.9% | 71.8% | 3,423 |
| 2026-11-29 | 68 | 451,538 | 52.7% | 66.7% | 3,405 |
| 2026-12-01 | 72 | 478,737 | 53% | 71.8% | 3,538 |
| 2026-12-02 | 76 | 505,751 | 55% | 80.8% | 3,337 |
| 2026-12-03 | 80 | 532,991 | 53.8% | 73.1% | 3,513 |
| 2026-12-05 | 84 | 559,647 | 52.9% | 69.2% | 3,425 |
| 2026-12-05 | 88 | 586,211 | 54.1% | 73.1% | 3,349 |
| 2026-12-07 | 92 | 612,664 | 53.7% | 73.1% | 3,424 |
| 2026-12-08 | 96 | 639,443 | 54.1% | 78.2% | 3,552 |
| 2026-12-09 | 100 | 666,148 | 53.9% | 75.6% | 3,504 |
| 2026-12-10 | 104 | 693,250 | 53.6% | 66.7% | 3,267 |
| 2026-12-11 | 108 | 719,776 | 53.5% | 74.4% | 3,396 |
| 2026-12-12 | 112 | 746,722 | 54.2% | 75.6% | 3,281 |
| 2026-12-13 | 116 | 773,364 | 54.1% | 75.6% | 3,410 |
| 2026-12-14 | 120 | 800,085 | 52.6% | 64.1% | 3,422 |
| 2026-12-15 | 124 | 827,102 | 56.1% | 84.6% | 3,169 |
| 2026-12-16 | 128 | 853,354 | 53.9% | 70.5% | 3,508 |
| 2026-12-16 | 132 | 880,761 | 54.3% | 74.4% | 3,493 |
| 2026-12-17 | 136 | 907,419 | 54% | 75.6% | 3,327 |
| 2026-12-18 | 140 | 934,040 | 53.1% | 70.5% | 3,329 |
| 2026-12-19 | 144 | 960,907 | 53.9% | 71.8% | 3,335 |
| 2026-12-20 | 148 | 987,938 | 53.7% | 76.9% | 3,446 |
| 2026-12-22 | 152 | 1,014,809 | 53.5% | 74.4% | 3,584 |
| 2026-12-22 | 156 | 1,042,123 | 54.2% | 71.8% | 3,181 |
| 2026-12-23 | 160 | 1,069,152 | 54.4% | 73.1% | 3,426 |
| 2026-12-24 | 164 | 1,095,226 | 53.9% | 75.6% | 3,429 |
| 2026-12-25 | 168 | 1,122,067 | 53.7% | 67.9% | 3,321 |
| 2026-12-26 | 172 | 1,149,029 | 54.4% | 82.1% | 3,608 |
| 2026-12-27 | 176 | 1,175,327 | 52.7% | 62.8% | 3,490 |
| 2026-12-29 | 180 | 1,202,070 | 52.6% | 70.5% | 3,460 |
| 2026-12-29 | 184 | 1,228,831 | 54.4% | 76.9% | 3,416 |
| 2026-12-30 | 188 | 1,255,114 | 54.7% | 75.6% | 3,438 |
| 2026-12-31 | 192 | 1,281,583 | 55.5% | 83.3% | 3,358 |

Each row is one measurement. A single measurement of all players is good to about ±1 percentage point; one player's
bar in the second chart rests on far fewer points and is good to about ±3.

## The model

- **Situations.** A choice is always made in a situation the player can see: first or second serve and which court;
  returning a first or a second serve, and whether the server is coming in; the first ball after the player's own
  serve; a forehand or backhand rally ball, with the opponent covering the cross-court, in the middle or caught on
  the line side, and with or without time to set up; a short ball; the opponent at the net; at full stretch.
- **Choices.** In each situation there is a short list of tactics (where to serve and with which serve, cross-court,
  down the line, sharp angle, slice, drop shot, lob, into the open court, behind the opponent, heavy and deep, low at
  the feet, approach, the two passing shots), each with a base weight from the player's style.
- **Reward.** When a point ends, every choice the winner made in it is credited (+1) and every choice the loser made
  is blamed (−1), the latest choice in full and each earlier one 0.6 times as much as the one after it.
- **Update.** Each choice keeps a value *q* between −1 and 1, moved a small step toward each new result
  (*q* ← *q* + α·(*r* − *q*), α = 0.03 in training, 0.05 in match play).
- **Policy.** A tactic is chosen with probability proportional to *weight · e^(β·q)* (β = 1.5 in training so the
  players keep trying things, 2.6 in match play so they use what they know). Nothing is ever ruled out.
- **Self-play.** In a round every player plays a short set against every other player, serving first once and second
  once, all learning at the same time — so each one is learning against opponents who are learning too.
- **In the game.** The published game starts from these values. On Rookie the opponent ignores them, on Pro and
  Legend it plays them, and it keeps learning from the person it is playing; that part stays in the browser.

## The playbook

What each player came to prefer and to avoid. The number is how far the tactic's learned value sits above or below
the average of the other choices in the same situation.

<details><summary><b>Djokovic</b> — 52.6% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, forehand | pass down the line | +0.70 |
| Opponent at the net, backhand | pass down the line | +0.50 |
| Forehand rally, opponent covering cross-court, hurried | heavy and deep down the middle | +0.43 |
| Short ball, opponent caught on the line side | sharp angle | +0.41 |

| Situation | Avoids | Value |
|---|---|---|
| Short ball, opponent caught on the line side | approach and come in | -0.61 |
| First ball after own serve, forehand | drop shot | -0.54 |
| Opponent at the net, forehand | low at the feet | -0.47 |

</details>

<details><summary><b>Nadal</b> — 55.6% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, forehand | pass down the line | +0.63 |
| Return of a second serve | heavy and deep down the middle | +0.53 |
| Backhand rally, opponent in the middle, hurried | heavy and deep down the middle | +0.48 |
| Forehand rally, opponent caught on the line side, hurried | cross-court | +0.47 |

| Situation | Avoids | Value |
|---|---|---|
| Short ball, opponent caught on the line side | approach and come in | -0.52 |
| Return of a second serve | slice | -0.46 |
| First ball after own serve, forehand | drop shot | -0.46 |

</details>

<details><summary><b>Alcaraz</b> — 59.7% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Short ball, opponent in the middle | drop shot | +0.75 |
| First ball after own serve, forehand | drop shot | +0.72 |
| Backhand rally, opponent in the middle | drop shot | +0.70 |
| Forehand rally, opponent covering cross-court | drop shot | +0.67 |

| Situation | Avoids | Value |
|---|---|---|
| Short ball, opponent in the middle | down the line | -0.64 |
| Short ball, opponent caught on the line side | down the line | -0.62 |
| Short ball, opponent in the middle | hard into the open court | -0.58 |

</details>

<details><summary><b>Federer</b> — 52.9% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Short ball, opponent in the middle | sharp angle | +0.48 |
| Short ball, opponent in the middle | cross-court | +0.43 |
| First ball after own serve, forehand | cross-court | +0.42 |
| Short ball, opponent covering cross-court | cross-court | +0.42 |

| Situation | Avoids | Value |
|---|---|---|
| Short ball, opponent caught on the line side | approach and come in | -0.52 |
| Short ball, opponent in the middle | approach and come in | -0.41 |
| Second serve type, left court | slice | -0.37 |

</details>

<details><summary><b>Sinner</b> — 57.1% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Short ball, opponent covering cross-court | cross-court | +0.45 |
| Return of a first serve | safe and deep | +0.40 |
| Short ball, opponent in the middle | cross-court | +0.36 |
| Opponent at the net, backhand | pass down the line | +0.35 |

| Situation | Avoids | Value |
|---|---|---|
| Return of a second serve against a serve-and-volleyer | low at the feet | -0.48 |
| Opponent at the net, forehand | low at the feet | -0.46 |
| First ball after own serve, backhand | drop shot | -0.44 |

</details>

<details><summary><b>Medvedev</b> — 57.8% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, backhand | pass down the line | +0.65 |
| Opponent at the net, forehand | pass down the line | +0.52 |
| Return of a second serve | safe and deep | +0.43 |
| Forehand rally, opponent in the middle | heavy and deep down the middle | +0.40 |

| Situation | Avoids | Value |
|---|---|---|
| Opponent at the net, backhand | low at the feet | -0.51 |
| First ball after own serve, backhand | drop shot | -0.47 |
| Backhand rally, opponent covering cross-court, hurried | drop shot | -0.46 |

</details>

<details><summary><b>Zverev</b> — 54.9% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, backhand | pass down the line | +0.51 |
| Short ball, opponent in the middle | cross-court | +0.41 |
| Backhand rally, opponent caught on the line side | heavy and deep down the middle | +0.38 |
| Short ball, opponent covering cross-court | sharp angle | +0.38 |

| Situation | Avoids | Value |
|---|---|---|
| Opponent at the net, backhand | low at the feet | -0.44 |
| Return of a second serve against a serve-and-volleyer | low at the feet | -0.43 |
| Opponent at the net, forehand | low at the feet | -0.38 |

</details>

<details><summary><b>de Minaur</b> — 55.1% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Forehand rally, opponent in the middle, hurried | heavy and deep down the middle | +0.47 |
| Opponent at the net, backhand | pass down the line | +0.46 |
| First ball after own serve, backhand | heavy and deep down the middle | +0.39 |
| Backhand rally, opponent covering cross-court | heavy and deep down the middle | +0.39 |

| Situation | Avoids | Value |
|---|---|---|
| Forehand rally, opponent in the middle, hurried | down the line | -0.50 |
| Forehand rally, opponent caught on the line side, hurried | down the line | -0.48 |
| Opponent at the net, backhand | low at the feet | -0.44 |

</details>

<details><summary><b>Sampras</b> — 55.9% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Backhand rally, opponent caught on the line side | drop shot | +0.38 |
| Backhand rally, opponent in the middle, hurried | drop shot | +0.34 |
| Second serve type, left court | kick | +0.34 |
| Forehand rally, opponent covering cross-court | slice | +0.33 |

| Situation | Avoids | Value |
|---|---|---|
| Backhand rally, opponent covering cross-court | hard into the open court | -0.39 |
| Backhand rally, opponent caught on the line side | behind the opponent | -0.38 |
| Forehand rally, opponent in the middle, hurried | hard into the open court | -0.36 |

</details>

<details><summary><b>Borg</b> — 63.6% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, backhand | pass down the line | +0.51 |
| Opponent at the net, forehand | pass down the line | +0.47 |
| Backhand rally, opponent in the middle, hurried | heavy and deep down the middle | +0.46 |
| Forehand rally, opponent in the middle, hurried | heavy and deep down the middle | +0.41 |

| Situation | Avoids | Value |
|---|---|---|
| Second serve placement, left court | down the T | -0.48 |
| Opponent at the net, forehand | low at the feet | -0.47 |
| Opponent at the net, backhand | low at the feet | -0.46 |

</details>

<details><summary><b>Agassi</b> — 57.4% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, forehand | pass down the line | +0.73 |
| Opponent at the net, backhand | pass down the line | +0.51 |
| Return of a first serve against a serve-and-volleyer | safe and deep | +0.42 |
| Forehand rally, opponent covering cross-court | heavy and deep down the middle | +0.40 |

| Situation | Avoids | Value |
|---|---|---|
| Opponent at the net, forehand | low at the feet | -0.60 |
| Opponent at the net, backhand | low at the feet | -0.57 |
| Forehand rally, opponent covering cross-court | drop shot | -0.46 |

</details>

<details><summary><b>Murray</b> — 52.4% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Opponent at the net, forehand | pass down the line | +0.54 |
| Backhand rally, opponent covering cross-court | heavy and deep down the middle | +0.43 |
| Backhand rally, opponent in the middle | heavy and deep down the middle | +0.42 |
| Opponent at the net, backhand | pass down the line | +0.41 |

| Situation | Avoids | Value |
|---|---|---|
| Opponent at the net, forehand | low at the feet | -0.49 |
| Return of a second serve against a serve-and-volleyer | low at the feet | -0.42 |
| Backhand rally, opponent covering cross-court | drop shot | -0.42 |

</details>

<details><summary><b>McEnroe</b> — 51.1% of points against the untrained twin</summary>

| Situation | Prefers | Value |
|---|---|---|
| Short ball, opponent in the middle | drop shot | +0.79 |
| Short ball, opponent caught on the line side | drop shot | +0.70 |
| Short ball, opponent covering cross-court | drop shot | +0.68 |
| Forehand rally, opponent covering cross-court, hurried | slice | +0.49 |

| Situation | Avoids | Value |
|---|---|---|
| Short ball, opponent in the middle | hard into the open court | -0.49 |
| Backhand rally, opponent covering cross-court, hurried | hard into the open court | -0.41 |
| Short ball, opponent caught on the line side | down the line | -0.40 |

</details>

## What the data says

The shots the players play while training are analysed in **[analysis/](analysis/README.md)**: correlation, entropy and
mutual information, PCA and K-means of the playing styles, decision trees and KNN, and cross-validation — including
of the learning itself.

## Reproduce it

```
node tools/train.js 4          # four more rounds, then one measurement appended to history.json
node tools/train.js 8 4 curve  # eight rounds, measuring after every round (four sets per player)
node tools/train.js eval 40    # measure only, player by player
node tools/report.js           # redraw this page from history.json and learned.js
```

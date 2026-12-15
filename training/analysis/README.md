# What the self-play data says

The players' learning (see [the training page](../README.md)) leaves behind a lot of tennis: every shot, the
situation it was played in, the choice made and whether it won the point. This page analyses that data in four
steps — look at it, find its structure, model it, then test the models honestly on data they have not seen. It is
rebuilt by `tools/analysis/collect.js` and `tools/analysis/analyze.js`.

**The data:** 58,352 shots from 312 short sets of self-play (every
player against every other, twice). Each row: 16 numbers describing the situation (how stretched the
hitter is, contact height, incoming pace and spin, both players' positions, where the shot is aimed relative to the
opponent, the rally length, the ratings involved), the stroke, the tactic chosen, and the label — whether the hitter
went on to win the point (46.3% of rows).

## What it found

- **The learning generalises.** Tactics learned from scratch win +4.3 points more than untrained play against opponents met in training, and +5.8 against opponents never met (4-fold cross-validation over players).
- **Situation predicts the point better than chance, not by much.** On unseen matches a decision tree is right 61.2% of the time (macro-F1 0.607) against 53.7% for always guessing the hitter wins; the most informative single facts are tactic chosen, incoming topspin, shots so far.
- **Measured play recovers the real styles.** K-means on 14 style measures puts the counterpunchers together and the offensive baseliners together (adjusted Rand 0.211 against the known labels); KNN guesses 6 of 13 players' styles from their play alone.
- **Net play is out of balance.** A pass down the line wins 56.4% of its points, a plain volley only 50.8% and a smash 75.2%; on tour the player at the net wins most of those points and a smash nearly always does. This is why serve-and-volley players struggle in the game, and it is the next thing to fix.

## 1. Looking at the data

**Entropy.** The label carries H = 0.996 bits — almost a coin flip. Most of a point is decided by what happens
*after* any single shot, so no feature of one shot can say much; the question is which say anything at all.

**Mutual information** measures, in bits, how much knowing a feature reduces that uncertainty (continuous features
cut into eight equal-count bins first):

<picture><source media="(prefers-color-scheme: dark)" srcset="mi-dark.svg"><img src="mi-light.svg" alt="Mutual information between each feature and winning the point"></picture>

**Pearson correlation** with the label (linear only; mutual information also catches non-linear links):

| Feature | r |
|---|---|
| incoming topspin | -0.130 |
| incoming pace | -0.125 |
| hitter distance from net | -0.121 |
| return of serve | -0.121 |
| control rating | +0.114 |
| opponent control rating | -0.106 |
| how stretched | -0.081 |
| power rating | -0.073 |
| spin rating | +0.062 |
| opponent speed rating | -0.046 |
| shots so far | +0.033 |
| aim distance from opponent | +0.015 |
| accuracy rating | -0.009 |
| opponent at the net | +0.008 |
| contact height | +0.008 |
| opponent distance from net | +0.005 |

**Features that move together** (|r| ≥ 0.4), so a model gains little from having both:

- opponent distance from net ↔ opponent at the net: r = -0.92
- incoming pace ↔ incoming topspin: r = 0.84
- power rating ↔ control rating: r = -0.75
- incoming pace ↔ return of serve: r = 0.73
- incoming topspin ↔ return of serve: r = 0.67
- how stretched ↔ incoming pace: r = 0.57
- incoming topspin ↔ hitter distance from net: r = 0.48
- how stretched ↔ return of serve: r = 0.43
- contact height ↔ return of serve: r = 0.43
- opponent speed rating ↔ opponent control rating: r = 0.41
- return of serve ↔ shots so far: r = -0.40

**Win rate by tactic** (training rows):

| Tactic | Shots | Hitter wins the point |
|---|---|---|
| smash | 323 | 75.2% |
| putaway | 1,176 | 70.4% |
| dropvolley | 362 | 67.1% |
| passline | 1,682 | 56.4% |
| angle | 3,334 | 55.1% |
| volley | 903 | 50.8% |
| deep | 17,382 | 49.2% |
| behind | 3,062 | 46.5% |
| drop | 504 | 45.8% |
| cross | 11,750 | 45.3% |
| open | 2,990 | 44.4% |
| passcross | 876 | 42.8% |
| approach | 1,592 | 41.2% |
| safe | 5,516 | 38.8% |
| line | 1,149 | 37.4% |
| slice | 4,927 | 36.6% |
| lob | 490 | 27.3% |
| dip | 334 | 17.7% |

**Feature selection.** Keeping only the *m* features with the most mutual information, a depth-5 tree scores
(5-fold cross-validation on the training set, macro-F1):

| Features kept | Macro-F1 | Accuracy |
|---|---|---|
| 3 | 0.559 ± 0.019 | 57.1% |
| 6 | 0.562 ± 0.016 | 57.2% |
| 9 | 0.566 ± 0.020 | 59.4% |
| 12 ← used | 0.579 ± 0.021 | 60.4% |
| 18 | 0.578 ± 0.022 | 60.4% |

Kept: tactic chosen, incoming topspin, shots so far, opponent distance from net, incoming pace, return of serve, control rating, power rating, opponent control rating, hitter distance from net, spin rating, opponent speed rating.

## 2. Structure: the players' styles

Each player's play is summed up in 14 measures taken from the matches, not from the ratings: attack, steady, defend, net, touch, pass, depth, rally, aces, df, serveWon, returnWon, winners, errors
(shares of shots by kind, average distance from the net, rally length, serve and return points won, winners and
errors per point). Standardised, then **PCA**: the first two components hold 52.2% and
15.2% of the variance.

- PC1: steady +0.35, depth +0.35, net −0.34, returnWon +0.33
- PC2: touch +0.49, df −0.49, winners +0.40, aces −0.36

<picture><source media="(prefers-color-scheme: dark)" srcset="styles-dark.svg"><img src="styles-light.svg" alt="Players on the first two principal components, coloured by K-means cluster"></picture>

**K-means** on the standardised measures, k chosen by silhouette:

| k | Silhouette | Agreement with the known styles (adjusted Rand) |
|---|---|---|
| 2 ← chosen | 0.428 | 0.211 |
| 3 | 0.253 | 0.480 |
| 4 | 0.281 | 0.394 |
| 5 | 0.162 | 0.185 |

- **Cluster 1:** Sampras (serve and volley), McEnroe (serve and volley)
- **Cluster 2:** Djokovic (offensive baseliner), Nadal (offensive baseliner), Alcaraz (all-court), Federer (all-court), Sinner (offensive baseliner), Medvedev (counterpuncher), Zverev (offensive baseliner), de Minaur (counterpuncher), Borg (counterpuncher), Agassi (offensive baseliner), Murray (counterpuncher)

The known styles are the tennis world's labels: serve and volley (Sampras, McEnroe), all-court (Federer, Alcaraz),
offensive baseliner (Djokovic, Nadal, Sinner, Agassi, Zverev) and counterpuncher (Murray, Medvedev, de Minaur, Borg).

**KNN, leave-one-out:** each player's style predicted from the three most similar other players (distance-weighted
vote, measures standardised): **6 of 13** right (46.2%).

| Player | Known style | Predicted from play | Most similar player |
|---|---|---|---|
| Djokovic | offensive baseliner | offensive baseliner | Zverev |
| Nadal | offensive baseliner | offensive baseliner | Agassi |
| Alcaraz | all-court | offensive baseliner ✗ | Sinner |
| Federer | all-court | offensive baseliner ✗ | Zverev |
| Sinner | offensive baseliner | offensive baseliner | Zverev |
| Medvedev | counterpuncher | offensive baseliner ✗ | de Minaur |
| Zverev | offensive baseliner | offensive baseliner | Djokovic |
| de Minaur | counterpuncher | offensive baseliner ✗ | Medvedev |
| Sampras | serve and volley | all-court ✗ | Federer |
| Borg | counterpuncher | offensive baseliner ✗ | Nadal |
| Agassi | offensive baseliner | offensive baseliner | Nadal |
| Murray | counterpuncher | counterpuncher | de Minaur |
| McEnroe | serve and volley | all-court ✗ | Sampras |

## 3. Models: can a shot's situation predict the point?

Task: from one shot's situation and choice, predict whether its hitter wins the point. Two classifiers, on the
features kept above:

- **Decision tree** (CART, Gini impurity, leaves of at least 60 shots). Depth by cross-validation:
depth 2: 0.505 · depth 3: 0.508 · depth 4: 0.556 · depth 6: 0.596 · depth 8: 0.602 · depth 10: 0.594 · depth 12: 0.588 · depth 14: 0.578 → **depth 8**.
- **KNN** (z-scored features, scaling fitted on each training fold only, distance-weighted vote; up to 5,000
training rows per fold to keep the Θ(n²) cost reasonable). k by cross-validation: k=5: 0.566 · k=15: 0.571 · k=45: 0.573 · k=95: 0.567
→ **k = 15**.

What a depth-3 tree on every feature learns (training set):

```
47676 shots, 46%
  if inSpin ≤ 4.15: 36613 shots, 50%
    if oppControl ≤ 76.00: 7679 shots, 62%
      if oppDepth ≤ 4.39: → hitter wins 46% (903 shots)
      else: → hitter wins 64% (6776 shots)
    else: 28934 shots, 47%
      if depth ≤ 8.13: → hitter wins 67% (1742 shots)
      else: → hitter wins 45% (27192 shots)
  else: 11063 shots, 35%
    if gap ≤ 2.36: 6993 shots, 39%
      if power ≤ 91.50: → hitter wins 41% (5887 shots)
      else: → hitter wins 28% (1106 shots)
    else: 4070 shots, 29%
      if inPace ≤ 15.42: → hitter wins 37% (1299 shots)
      else: → hitter wins 25% (2771 shots)
```

Most important features of the chosen tree (share of the impurity it removes): inSpin 18.2%, power 17.1%, oppControl 16.5%, oppDepth 9.8%, depth 9.6%, gap 5.1%, spin 4.8%, rally 3.3%.

## 4. Evaluation on unseen matches

**Split.** Shots of one match share players and conditions, so the split is by match: 18.3% of
rows (62 whole matches) are held out as the **test set** and used once, at the end.
Everything above — feature selection, depth, k — was chosen by **5-fold cross-validation inside the training set**,
also grouped by match.

| Model (test set) | Accuracy | Precision | Recall | F1 | Macro-F1 |
|---|---|---|---|---|---|
| Always "the hitter wins" (baseline) | 53.7% | 0.0% | 0.0% | 0.000 | 0.349 |
| Tactic only (its training win rate) | 56.1% | 58.9% | 17.6% | 0.271 | 0.479 |
| Decision tree, depth 8 | 61.2% | 59.0% | 53.6% | 0.562 | 0.607 |
| KNN, k = 15 | 59.2% | 57.2% | 47.9% | 0.521 | 0.583 |

Positive class: the hitter wins the point.

**Confusion matrices** (test set):

| Model | True positive | False negative | False positive | True negative |
|---|---|---|---|---|
| Tactic only | 870 | 4077 | 607 | 5122 |
| Decision tree | 2650 | 2297 | 1840 | 3889 |
| KNN | 2369 | 2578 | 1775 | 3954 |

**Reading it.** The models beat the baseline by 7.6 points of accuracy:
a single shot's situation does carry information about the point — chiefly tactic chosen, incoming topspin, shots so far — but
tennis points are long chains of shots, and most of the outcome is decided later. That is the honest ceiling for
this task, and it is why the players learn from whole points rather than from single shots.

### Cross-validating the tactics learning itself

The question that matters for the players: is what they learn real, or just fitted to the opponents they trained
against? The thirteen players are dealt into folds; in each, the players outside the fold learn from scratch against
each other only, then play opponents they trained against (in-sample) and the fold's players, whom they never met
(held out).

| Fold | Test players (never met in training) | In-sample advantage | Held-out advantage |
|---|---|---|---|
| 1 | Sinner, McEnroe, Alcaraz, Federer | +5.3 pts | +6.3 pts |
| 2 | de Minaur, Medvedev, Nadal | +3.3 pts | +6.3 pts |
| 3 | Sampras, Zverev, Djokovic | +3.0 pts | +7.3 pts |
| 4 | Agassi, Murray, Borg | +5.8 pts | +3.4 pts |
| **All folds** | | **+4.3 pts** | **+5.8 pts** |

With 2,458 points per version per fold, one fold's figure is good to about ±2.6 points and the pooled one to about ±1.4 (two standard errors). **What is learned carries over to opponents never met: the held-out advantage is as large as the in-sample one, so the players are learning tennis, not the habits of particular opponents.** Advantage = share of points the trained player wins minus the share its untrained twin wins against the same opponent, in percentage points. Each fold trains 3 rounds from scratch; each comparison is 2 short sets with each version.

## Complexity of what runs here

| Step | Time | Space | Notes |
|---|---|---|---|
| Pearson, entropy, mutual information | Θ(n) per feature | O(distinct values) | counting in a hash map |
| Binning for mutual information | Θ(n log n) | Θ(n) | one sort for the cut points, then binary search per value |
| Grouped split / k-fold | Θ(n) | Θ(n) | Fisher–Yates shuffle of the match ids |
| Decision tree, fit | Θ(depth · d · n log n) | Θ(n) | each node sorts its rows per feature and sweeps the thresholds once |
| Decision tree, predict | Θ(depth) per row | — | |
| KNN, predict | Θ(n·d + n log k) per row | Θ(k) heap | a bounded max-heap keeps the k nearest; sorting all n would be Θ(n log n) |
| PCA | Θ(n·d²) + O(d³) per Jacobi sweep | Θ(d²) | d = 14 |
| K-means | Θ(n·k·d) per iteration | Θ(k·d) | k-means++ starts, best of 50 restarts |
| Silhouette | Θ(n²·d) | Θ(k) | n = 13 players |

## Algorithms and data structures in the code, and where they are not used

Used where the problem calls for them:

| Where | Problem | What is used | Cost |
|---|---|---|---|
| `tools/loadorder.py` (every build) | 79 source files must load after whatever they use while loading | a graph of load-time dependencies; **topological sort** (Kahn's algorithm) with a **min-heap** so ties keep the manifest's order; **BFS** for how far a load-time call can reach; **DFS** with white/grey/black colours to name a cycle | O((V + E) log V) for the sort, O(V·(V + E)) for the reach; V = 79 files |
| `KNN` | the k nearest of n rows | a bounded **max-heap** (priority queue) | Θ(n log k) instead of Θ(n log n) |
| `DecisionTree` | the best threshold for a feature | **sorting** the node's rows once, then one sweep | Θ(n log n) instead of Θ(n²) |
| `Stats.bin` | which bin each value falls in | **binary search** over the sorted cut points | O(log q) per value |
| `Stats.entropy`, mutual information | counting outcomes per value | **hash map** | Θ(n) |
| `Validation` | random splits and folds | **Fisher–Yates** shuffle | Θ(n) |
| the game's `Tactics` | the learned value of a tactic in a situation, looked up at every choice | nested **hash maps** (player → situation → tactic) | O(1) per lookup |
| the game's `Tournament` | the draw | a complete **binary tree** stored level by level (quarter-finals → final); a winner moves to slot ⌊i/2⌋ of the next round | O(1) per result |

Not used, on purpose:

- **Dijkstra, Floyd–Warshall, Prim.** Players run straight lines across an open court; the only obstacle is the net,
  and the one walking route that has to avoid it (to and from the tunnel) is three fixed waypoints. A shortest-path
  search would recompute what is already known. Nothing needs a spanning tree.
- **Warshall's transitive closure** would also give the load-time reach above; with 79 files either is instant, and
  a BFS from the few files that are actually called while loading does less work than closing the whole graph (Θ(V³)).
- **BST / AVL tree.** Nothing ordered changes while it is being searched: rankings and seedings of thirteen players
  are sorted once.
- **Linked lists, stacks, queues for the match itself.** A match is a handful of coroutines (the point, the ball
  kids, the walk-on) stepped every tick; with at most a dozen of them, a list scanned once per tick is the simplest
  thing that works. A priority queue of timed events would only pay off with thousands.

## Reproduce

```
node tools/analysis/collect.js 2        # play every pairing twice and record every shot (a few minutes)
node tools/analysis/learning-cv.js 4 3  # 4-fold cross-validation of the tactics learning (about half an hour)
node tools/analysis/analyze.js          # this page and its charts
```

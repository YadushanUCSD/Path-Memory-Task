# Path Choice Task

A browser game for studying policy compression. On each trial, two random routes flash on a 6×6 board. The player picks one and walks it from memory. The question is whether people choose a **longer** route when it's **less complex**, meaning it has fewer turns.

**Play:** open `index.html` in any browser, or use this repo's GitHub Pages link.

## A trial

1. **Flash.** Two routes light up for a few seconds (3 s by default). Each has a ringed start square and a marked end square.
2. **Choose.** The board clears and only the two start rings stay visible. The player taps the start of the route they want.
3. **Walk.** The player walks that route to its end with the arrow keys, WASD, the on-screen pad, or by tapping squares. Back (or Backspace or Z) undoes a step. Going back from the start lets the player pick the other route. **Give up** ends the trial.
4. **Reward.** Walking the chosen route exactly earns points (10 by default). Leaving the route, giving up, or running out of time earns nothing. A running score and per-trial feedback keep players on the route they picked.

## How routes are made

- **No loops.** Each route starts on a random square and bends in only one vertical and one horizontal direction, for example only up and right.
- **Varied length and complexity.** Routes are 3–9 moves long by default and are sampled evenly across length and complexity combinations. See *Complexity* below for how complexity is measured.
- **Kept apart.** The two routes never share or touch squares, so they can't be confused.
- **Conflict trials.** By default, half the trials are conflict trials. In these, the longer route is at least 2 moves longer and at least 0.25 bits less complex, which is the key comparison. The other trials pair routes at random, excluding conflict pairs.

## Complexity

Complexity is **policy complexity**: the mutual information between states and actions, as defined by Lai & Gershman (2024, *PLOS Computational Biology*, Eq 9):

```
I(S;A) = Σ_s P(s) Σ_a π(a|s) log2[ π(a|s) / P(a) ],   where P(a) = Σ_s P(s) π(a|s)
```

A route is treated as a policy:

- Each square the player moves from is a **state**. That's every square on the route except the last, and each one is weighted equally.
- The move made from that square (U, D, L or R) is the **action**.

A route always makes the same move from a given square, so I(S;A) works out to the entropy of the route's moves, in bits.

| Route | Moves | I(S;A) (bits) |
|---|---|---|
| Straight line | `RRRRR` | 0 |
| Almost straight | `UUUUUUUUR` | 0.50 |
| Mostly up | `UUUUUUURR` | 0.76 |
| Staircase | `RRUURR` | 0.92 |
| Half up, half right | `UUURRR` | 1.00 |
| Zig-zag | `RURURU` | 1.00 |

Routes only use two directions, so complexity ranges from 0 to 1 bit. A route that mostly repeats one move can be run with a single default action plus a few exceptions, so it's cheap. A route that splits its moves evenly between two directions needs the most information about where the player is. The order of the moves doesn't affect this measure, only how often each one is used. That's why the zig-zag and the L-shape score the same. The number of turns is still recorded separately in the data.

## Hidden target

On each trial, one of the two routes is picked at random as the **target**. The player never sees which one it is. It's recorded so you can analyse how often the player chose the target, and whether the target was simpler or more complex, and shorter or longer, than the other route.

## Settings

Open **Experimenter settings** on the start screen to change:

- the number of trials and the share of conflict trials
- the route length range and the flash time
- the reward and an optional cost per move, which makes longer routes pay less
- whether the score is shown to the player
- an optional response deadline that shrinks across trials

## Data

The end screen shows two summary tables:

- **Simpler vs shorter:** how often the player chose the simpler route and how often they chose the shorter route. Results are shown for all trials, conflict trials and other pairs. Trials where the routes tie on a measure are left out of that measure's rate.
- **Hidden target:** how often the player chose the target, overall and broken down by whether the target was simpler, more complex or equally complex, and whether it was shorter, longer or the same length.

**Copy CSV** or **Copy JSON** exports one row per trial. Each row includes:

- both routes: start square (row and column from the top-left, starting at 0), moves, length, complexity in bits (`a_complexity_bits`, `b_complexity_bits`) and number of turns
- which route is shorter, which is simpler, and whether the trial is a conflict trial
- which route was the target, and whether it was shorter or longer and simpler or more complex than the other route
- the player's first and final choice, and whether they chose the shorter route, the simpler route and the target
- the path they walked, the outcome, and whether they walked the route exactly
- points earned and running total
- the reaction time to pick a start, and the total time
- the number of route switches and undos
- a time-stamped log of every action

The game doesn't save data anywhere. Each session's results stay in that browser until they're copied out.

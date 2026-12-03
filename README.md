# Path Choice Task

A browser game for studying policy compression. On each trial, two random routes flash on a 6×6 board. The player picks one and walks it from memory. The question is whether people choose a **longer** route when it's **less complex**, meaning it has fewer turns.

**Play:** open `index.html` in any browser, or use this repo's GitHub Pages link.

## A trial

1. **Flash.** Two routes light up for a few seconds (3 s by default). Each has a ringed start square and a marked end square.
2. **Choose.** The board goes dark and only the two start rings stay visible. The player taps the start of the route they want.
3. **Walk.** The player walks that route to its end with the arrow keys, WASD, the on-screen pad, or by tapping squares. Back (or Backspace or Z) undoes a step. Going back from the start lets the player pick the other route. **Give up** ends the trial.
4. **Reward.** Walking the chosen route exactly earns points (10 by default). Leaving the route, giving up, or running out of time earns nothing. A running score and per-trial feedback keep players on the route they picked.

## How routes are made

- **No loops.** Each route starts on a random square and bends in only one vertical and one horizontal direction, for example only up and right.
- **Varied length and complexity.** Routes are 3–9 moves long by default. A route's **complexity** is its number of turns, meaning how many times it changes direction. Routes are sampled evenly across length and complexity combinations.
- **Kept apart.** The two routes never share or touch squares, so they can't be confused.
- **Conflict trials.** By default, half the trials are conflict trials. In these, the longer route is at least 2 moves longer and at least 2 turns simpler, which is the key comparison. The other trials pair routes at random, excluding conflict pairs.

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

- both routes: start square (row and column from the top-left, starting at 0), moves, length and complexity
- which route is shorter, which is simpler, and whether the trial is a conflict trial
- which route was the target, and whether it was shorter or longer and simpler or more complex than the other route
- the player's first and final choice, and whether they chose the shorter route, the simpler route and the target
- the path they walked, the outcome, and whether they walked the route exactly
- points earned and running total
- the reaction time to pick a start, and the total time
- the number of route switches and undos
- a time-stamped log of every action

The game doesn't save data anywhere. Each session's results stay in that browser until they're copied out.

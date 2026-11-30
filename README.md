# Path Memory Task

A browser game for studying policy compression. Players learn three routes across a 6×6 board, then choose between a learned route and a new one after a brief glimpse.

**Play:** open `index.html` in any browser, or use the GitHub Pages link for this repo once Pages is turned on.

## How it works

**Learning phase.** Players learn three routes from the bottom-left start to the top-right finish:

| Path | Moves | Turns |
|---|---|---|
| Green (easy) | `UUUUURRRRR` | 1 |
| Yellow (medium) | `RRUUURRRUU` | 3 |
| Red (hard) | `RUURURRURU` | 7 |

Every path moves only up and right, so none of them loop and all are 10 moves long. They differ only in the number of turns. In each trial, the path is shown for a few seconds and then hidden, and the player walks it from memory. The default is 5 trials per colour.

**Test phase.** Each trial briefly shows two routes:

- One of the learned paths, picked at random and shown in its own colour.
- A new random path, shown in blue.

The new path never touches the learned one except at the start and finish, so the player's first move shows which route they picked. New paths are sampled evenly across turn counts, so a new path can be simpler than, equal to, or more complex than the learned one.

Players move with the arrow keys, WASD, the on-screen pad, or by tapping a square. To undo a move, they press **Back**, Backspace or Z, or step back onto the previous square.

## Settings

Open **Experimenter settings** on the start screen to change:

- study and flash durations
- number of trials
- learning order: blocked or interleaved
- learning feedback
- test path colours
- an optional response deadline that shrinks across test trials, for time pressure
- a skip-learning option for piloting

## Data

At the end of a session, the summary tables show learning accuracy and test choices. Use **Copy CSV** or **Copy JSON** to export one row per trial, including:

- the path colour, the learned path and the new path, plus their turn counts
- the path the player actually walked
- `choice` and `initial_choice`: learned or new
- `followed`: learned, new or deviated
- whether the new path was simpler, equal or more complex
- the first-move reaction time and total time
- the number of undos
- a time-stamped log of every action

The game doesn't save data anywhere. Each session's results stay in that browser until they're copied out.

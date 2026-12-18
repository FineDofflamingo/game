# Emoji showdown

A live two-player emoji riddle duel. Each of you plays on your own phone.

- One emoji clue at a time: a movie or a book
- 15 seconds to type your guess
- Guesses stay hidden until both players have answered, then both are revealed with ✓ or ✗
- 20 riddles in random order, plus a tiebreaker if it's a draw
- The loser plans and pays for the next date

## How it runs

`index.html` is a single page hosted as a Claude artifact. It uses the artifact's
shared database (`claude.use("db")`) and user identity (`claude.use("user")`) to
keep both phones in sync, so it **only works when opened from its claude.ai link**.
Opened as a plain file in a browser, it shows "Sign in to play".

Database layout:

| Path | What it holds | Who writes it |
|---|---|---|
| `game/state` | round id, phase, seated players, question order, current question, flips/skips | either player |
| `players/<id>` | name, lobby round, answers keyed by `<round>_<step>` | only that player |

## Editing the riddles

The riddles are in the `Q` array at the top of the script. Each answer is
base64-encoded so it isn't readable at a glance. `|` separates accepted answers,
e.g. `btoa("Batman|The Dark Knight")`.

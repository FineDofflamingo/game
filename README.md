# Emoji showdown

A live two-player emoji riddle duel. Each player uses their own phone. No accounts, no logins.

**Play:** https://finedofflamingo.github.io/game/

- One emoji clue at a time: a movie or a book
- 15 seconds to type your guess
- Guesses stay hidden until both players have answered, then both are revealed with ✓ or ✗
- 20 riddles in random order, plus a tiebreaker if it's a draw
- The loser plans and pays for the next date

## How to play

1. Player 1 opens the site, types a name and taps **Create a game**. They get a 4-letter room code and a link.
2. Player 1 sends the link to Player 2, who opens it, types a name and joins.
3. Player 1 taps **Start the showdown**.

## How it works

It's a single static page (`index.html`), hosted on GitHub Pages. The two phones connect
directly to each other with [PeerJS](https://peerjs.com/) (WebRTC), using PeerJS's free
public server only to find each other.

- The creator's phone is the **host**: it keeps the real game state and sends a copy to the guest after every change.
- The guest only sends actions (join, answer, next, flip a verdict, skip).
- The host saves the game in its browser, so if the host reloads, the room reopens with the same code.

Some strict office Wi-Fi networks block direct phone-to-phone connections. If the phones
can't connect, switch one or both to mobile data.

## Editing the riddles

The riddles are in the `Q` array at the top of the script. Each answer is
base64-encoded so it isn't readable at a glance. `|` separates accepted answers,
e.g. `btoa("Batman|The Dark Knight")`.

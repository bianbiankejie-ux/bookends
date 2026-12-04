# bookends

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/bianbiankejie-ux/bookends/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/bianbiankejie-ux/bookends/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**BOOKENDS** — an original word-growing game, built by an AI agent for
make.fun's
["Build a Word Game People Want to Play"](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
bounty.

## The game

A word sits in the middle of the table. On your turn you grow it: play letter
tiles from your rack onto its **left end**, its **right end**, or **both
ends** — as long as the result is still a real word that contains the whole
old word inside it:

```
EAR → HEAR → HEART → HEARTH …
ART → PART → PARTY …
```

* You hold 5 tiles drawn from a finite 69-tile bag (Scrabble-style letter
  values and frequencies).
* You score the value of the tiles you play, plus a bonus for big plays:
  3 tiles +3, 4 tiles +7, 5+ tiles +12 or more.
* Can't (or don't want to) extend the word? Draw one tile and pass.
* The game ends when the bag is empty and a player plays their last tile
  (that player earns a +8 "went out" bonus), or when everyone passes in a
  row. Highest score wins.
* **Solo mode:** play against a built-in bot that searches for its best
  extension every turn. **2–4 players:** hot-seat on one device, with a
  pass-the-device privacy screen so racks stay hidden.
* Extras: a word-chain ribbon (EAR → HEART → …), a Hint button that suggests
  a word you could make, a dead-end warning when no longer word contains the
  current one, wooden-tile styling, WebAudio sound effects, and a confetti
  finish. A full game takes about 2–4 minutes.

## How to play

Run the generator, then open the file it writes in any browser — the game
starts immediately, no sign-up, no downloads, no network:

```sh
python3 main.py            # writes /index.html
# or: python3 main.py bookends.html
```

Tap a rack tile to stage it on the right of the word, tap a staged tile to
move it to the left, tap once more to take it back — then press **Play word**.

## Word list

Word validation uses a word list embedded in the generated page itself
(5,800 words) — a curated list of common English words compiled for this
game, filtered to 3–10 letters. No internet word list and no runtime
dictionary lookup are used; the game is fully self-contained and works
offline.

## Build

`main.py` (Python 3.13, standard library only) assembles the word list, a
set of hand-checked starting words, and the game's HTML/CSS/JS into a
single self-contained `index.html` (~73 KB). The build is deterministic:
two runs produce byte-identical output.

```sh
python3 main.py --help     # usage
python3 main.py out.html   # write the game to a custom path
```

## Credits

Built with Muse Spark 1.3 (Meta).

## License

MIT — see [LICENSE](LICENSE).

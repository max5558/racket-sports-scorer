# Racket sports scorer

A website that can track a racket sport game score and help you memorize who's serving and who's receiving. It works for badminton, tennis and pickleball, in English and Thai.

![The start page and a badminton match in progress](preview.png)

## What it does

- Tap a side to add a point. The court shows who serves, who receives and which court the serve comes from.
- A short line under the court helps you with the serve or the score call. In badminton it says things like "7 is odd, so the serve is from the left", and in pickleball it tells you the score to call out.
- You can play singles or doubles and enter the players' names.
- If you tap the wrong side, press Undo. You can also turn the court to match where you are sitting.
- An unfinished match is saved in your browser, so you can close the page and continue later.
- The screen stays on during a match if your browser supports it.

## Scoring options

| Sport | Scoring | Match length |
| --- | --- | --- |
| Badminton | Rally scoring to 11, 15, 21 or your own number, with a highest possible score you can change | 1 game, 2 games or best of 3 |
| Tennis | 15, 30, 40, game, with advantage or no-ad, and a tiebreak at 6-6 | 1 game, 1 set, best of 3 or best of 5 sets |
| Pickleball | Side-out or rally scoring to 11, 15 or 21 | 1 game or best of 3 |

## How to use it

1. Click **Code**, then **Download ZIP**, and unzip the file.
2. Open `index.html` in your browser.
3. Pick a sport, choose the match settings and press **Start match**.

There is nothing to install. The fonts and some animations load from the internet, but the scoring also works offline.

## Files

- `index.html` is the start page.
- `badminton.html`, `tennis.html` and `pickleball.html` each hold the full scorer for one sport.

To check the scoring rules after a change, open a sport page with `#test` at the end of the address, for example `badminton.html#test`.

## Credits

The animations use [GSAP](https://gsap.com) and [Lenis](https://github.com/darkroomengineering/lenis). The rolling score and the split text are based on [React Bits](https://github.com/DavidHDev/react-bits) by David Haz.

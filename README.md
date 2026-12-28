# Chip Tally

A mobile web app for tracking chip balances in card games (3–4 players) and working out who pays whom after several rounds.

## Live app

**https://huntzdk.github.io/ChipTally/**, hosted on GitHub Pages from the `main` branch (root folder). Every push to `main` updates the live app within a few minutes.

On iPhone, open the address in Safari and choose Share → Add to Home Screen to get the chip icon and a full-screen app.

## How data is saved

Games are saved in the browser on each phone (localStorage), so each phone has its own history. Clearing the browser's website data, deleting the Home Screen app or changing phones removes it. There is no server or database.

## Features

- **Round:** a chip grid with a **Left / Lost** switch for each player (tap anywhere on it to switch). *Left*: type the chips the player has left (boxes start filled with the starting chips). *Lost*: type the chips the player lost, which can be more than he started with. The app checks that won = lost (or that the chips on the table add up) and shows a round summary before saving.
- **Settlement:** each player's running balance and the fewest practical payments to settle up. Mark a game as paid & settled, or start a new game.
- **History:** every game, marked settled or not settled, with every round inside it.
- **Setup:** player names, 3 or 4 players, chip values (e.g. 1, 2, 5, 10 kr) and how many of each chip every player starts with.
- **Calculation checks:** Setup → Calculation checks runs the required test cases in the browser.

## Try it locally

Open `index.html` in a browser. No build step and no install needed.

## Files

- `index.html`: the whole app (no build step)
- `manifest.webmanifest`: Home Screen name, colours and icons
- `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: app icons

## Roll back

If an update breaks something, revert that commit on GitHub (or `git revert <commit>` and push). Pages republishes the previous version.

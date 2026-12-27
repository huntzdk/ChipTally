# Chip Tally

A mobile web app for tracking chip balances in card games (3–4 players) and working out who pays whom after several rounds.

## Current state

- `index.html` is a working prototype. It runs entirely in the browser and saves games in that browser only (localStorage).
- Not deployed yet. The planned setup is Cloudflare Pages (the page) + Cloudflare D1 (the database), kept completely separate from the Tongits project.

## Features in the prototype

- **Round:** enter each player's remaining chips per chip type (or a single total in kr). Boxes start filled with the starting chips. A round summary is shown before saving, with a warning if the table doesn't balance.
- **Settlement:** each player's running balance and the fewest practical payments to settle up. Mark a game as paid & settled, or start a new game.
- **History:** every game, marked settled or not settled, with every round inside it.
- **Setup:** player names, 3 or 4 players, chip values (e.g. 1, 2, 5, 10 kr) and how many of each chip every player starts with.
- **Calculation checks:** Setup → Calculation checks runs the required test cases in the browser.

## Try it locally

Open `index.html` in a browser. No build step and no install needed.

## Next steps

1. Confirm whether Tongits is on Cloudflare Pages or Workers.
2. Add a D1 database and a small API so games are saved online.
3. Deploy as a separate Cloudflare project (no changes to Tongits).

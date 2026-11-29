# Guess the Price

A daily price-guessing game: five products, one minute, how close can you get?

Play at https://guesspricegame.github.io/

- `index.html` is the whole game (one file, no build step). It is served by GitHub Pages.
- Questions, the daily schedule, scoring and the leaderboard live in Supabase (project `guess-the-price`).
  Prices never ship to the browser: the server reveals each price only after a guess is locked in.
- Questions are managed in the "Guess the Price question bank" sheet, then loaded into the `questions` table.
- A scheduled job keeps two weeks of daily puzzles planned ahead.

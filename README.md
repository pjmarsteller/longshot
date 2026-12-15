# Long Shot

A daily sports trivia game: name the answer nobody else thinks of. NFL, NBA, MLB, NHL, soccer and a mixed round.
Every right answer moves your pixel athlete down that sport's road to its Hall of Fame. The rarer your answer
(compared with everyone else who played), the farther you run.

- `index.html`: the whole game (no build step).
- `questions.json`: questions and accepted answers, built from public stats:
  NFL from nflverse (1999-2024), MLB from the Lahman database (through 2025), NHL from records.nhl.com,
  NBA from FiveThirtyEight's RAPTOR data (1977-2022), Premier League from Fantasy Premier League data (2016-17 on).
- Shared answers live in a Supabase table (`plays`). Each browser gets a random id; no names or accounts.
  The key in `index.html` is Supabase's public "publishable" key: the table only allows reading and adding
  plays, never editing or deleting.

Hosted free on GitHub Pages.

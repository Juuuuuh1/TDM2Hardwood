# 02: Cleaning 75 years of team names (planned)

**Question:** Over NBA history, how many different team names and abbreviations show up,
and how do you map them to today's 30 franchises?

**Why it's messy:** teams relocated (Seattle SuperSonics → Oklahoma City Thunder,
New Jersey Nets → Brooklyn Nets, Vancouver → Memphis), changed names (Charlotte Bobcats → Hornets,
New Orleans Hornets → Pelicans), and players traded mid-season show up with a `TOT` (total) row.

**TDM skill:** In the seminar I learned to find values that *don't* belong to an expected list
(`!(x %in% list)` in R, `~s.isin(list)` in pandas), then look at what they are with
`table()` / `value_counts()`. Same idea here: start from a list of the 30 current
abbreviations and investigate everything else.

**Plan**
1. Get player seasons for many years (`nba_api`, or a public CSV from Kaggle).
2. List the current 30 team abbreviations.
3. Find all rows whose team isn't in that list, then count them with `value_counts()`.
4. Build a mapping dictionary from old to current franchise, and apply it.
5. Do steps 2–3 in R too, as practice.

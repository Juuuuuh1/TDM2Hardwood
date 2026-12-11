# 02: Cleaning 75 years of team names

**Question:** Over NBA history, how many different team names and abbreviations show up,
and how do you map them to today's 30 franchises?

**Why it's messy:** teams relocated (Seattle SuperSonics → Oklahoma City Thunder,
New Jersey Nets → Brooklyn Nets, Vancouver → Memphis), changed names (Charlotte Bobcats → Hornets,
New Orleans Hornets → Pelicans), and players traded mid-season show up with a `TOT` (total) row.

**TDM skill:** In the seminar I learned to find values that *don't* belong to an expected list
(`!(x %in% list)` in R, `~s.isin(list)` in pandas), then look at what they are with
`table()` / `value_counts()`. Same idea here: start from a list of the 30 current
abbreviations and investigate everything else.

**Notebooks**
1. [cleaning_team_names.ipynb](cleaning_team_names.ipynb) (Python). Run project 01 first, because this one reuses its downloaded data.
2. [cleaning_team_names_R.ipynb](cleaning_team_names_R.ipynb) (**R**, the same project redone fully in R with `data.table`). Run the Python one first, because it saves the files the R version reads. It ends with an "R vs Python: what I noticed" table to fill in.

# 🏀 Data Mine → Hardwood

**What I learned in The Data Mine Seminar, applied to the NBA.**

This semester I took The Data Mine Seminar at Purdue. I learned R and Python (pandas),
how to filter, count and summarize data, how to clean messy data, how to work with
AI coding assistants critically, and how to build my first regression model.
I practiced on course datasets about things like airports, Star Wars and Spotify.

To prove to myself that I really learned these skills, and didn't just follow the examples,
I'm re-applying each one to something I care about: **basketball**.

> This repo contains **no course homework**. Every question, dataset and line of analysis here is my own,
> built on public NBA data.

## Projects

| # | Project | TDM skill it practices | Status |
|---|---|---|---|
| 01 | [The 3-point revolution](projects/01-three-point-revolution/) | Load data, group and average, plot a trend, filter rows | 🟡 Notebook ready, reflection to write |
| 02 | [Cleaning 75 years of team names](projects/02-cleaning-team-names/) (Python **and R**) | Finding values that don't belong (`%in%` / `isin` / `~`) | 🟡 Notebook ready, reflection to write |
| 03 | [Does shooting 3s win games?](projects/03-predicting-wins/) | Train/test split, linear regression, residuals, scoring on test data | 🟡 Notebook ready, reflection to write |

## Skills map

| Skill | Where I learned it (TDM) | Where I used it here |
|---|---|---|
| Reading data in R and pandas (`read.csv`, `fread`, `pd.read_csv`) | Early seminar projects | 01 |
| Filtering rows on several conditions | Early seminar projects | 01, 02 |
| Counting and summarizing (`table`, `value_counts`, `mean`) | Mid-semester projects | 01, 02 |
| Cleaning: finding values outside an expected list | Data-cleaning project | 02 |
| Working with AI assistants and checking their code | AI comparison project | All (see notes in each reflection) |
| Train/test split, regression line, residuals | Intro to ML project | 03 |
| Scoring a model on test data (R², RMSE), avoiding data leakage | New, learned for this repo | 03 |

Also see the [R ↔ pandas cheat sheet](cheatsheets/r-vs-pandas.md) I built from switching between the two languages all semester.

## Run it yourself

```bash
pip install -r requirements.txt
jupyter notebook
```

The Python notebooks download data from the NBA's public stats site through the
[`nba_api`](https://github.com/swar/nba_api) package and save it in `data/`.
The data isn't committed to this repo.
The R notebook in project 02 needs an R kernel with `data.table`, and reads the files the Python notebooks saved.

## Biggest takeaways
<!-- Fill in at the end of the semester: your top 3 lessons. -->
1. …
2. …
3. …

## What's next
- [ ] Run projects 01–03 and write the reflections
- [ ] Try a classification model (predict All-Star selections)
- [x] Redo one project fully in R: [project 02 in R](projects/02-cleaning-team-names/cleaning_team_names_R.ipynb) (run it and compare with Python)

---
*Data: NBA.com via `nba_api`. Not affiliated with the NBA or The Data Mine.*

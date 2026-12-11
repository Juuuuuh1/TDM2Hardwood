# 03: Does shooting 3s win games? (planned)

**Question:** Does a team's 3-point attempt rate (3PA / FGA) predict its win percentage?
What about 3-point *accuracy*?

**TDM skill:** In the seminar's intro to ML project I learned to split data into train and test sets,
plot a regression line, and explain residuals. This time I'll go one step further and
**evaluate the model on the test set** (R², RMSE), which I didn't get to in class.

**Plan**
1. Reuse the team-season data downloaded in project 01 (`data/team_stats_per_game.csv`).
2. Build features: `FG3A / FGA`, `FG3_PCT`, maybe `FT_PCT` and `REB`.
3. Use `train_test_split(test_size=0.2, random_state=42)`.
4. Fit `LinearRegression` on one feature, then on several, and compare test-set R².
5. Scatterplot + regression line; look at the biggest residuals. Which teams won much more
   or less than their shooting predicted?
6. Watch out: the league changed over time, so a 2000 team and a 2024 team aren't really
   comparable. Try modeling recent seasons only.

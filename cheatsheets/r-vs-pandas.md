# R ↔ pandas cheat sheet

I learned both R and Python (pandas) in The Data Mine Seminar, often solving the
same problem in each. These are the translations I kept looking up.
Examples use a data frame `df` of NBA player seasons.

| Task | R | pandas |
|---|---|---|
| Read a CSV | `df <- read.csv("file.csv")` | `df = pd.read_csv("file.csv")` |
| Read a *big* CSV fast | `library(data.table); df <- fread("file.csv")` | `pd.read_csv("file.csv", usecols=[...])` |
| First / last rows | `head(df, n=10)` / `tail(df)` | `df.head(10)` / `df.tail()` |
| Rows × columns | `dim(df)` | `df.shape` |
| Column names | `names(df)` | `df.columns` |
| Pick a column | `df$PTS` | `df["PTS"]` |
| Count each value | `table(df$TEAM)` | `df["TEAM"].value_counts()` |
| Most common first | `sort(table(df$TEAM), decreasing=TRUE)` | `value_counts()` already sorts |
| Mean, ignoring missing | `mean(df$PTS, na.rm=TRUE)` | `df["PTS"].mean()` (skips NaN by default) |
| Filter rows (AND) | `subset(df, TEAM=="IND" & PTS>=30)` | `df[(df["TEAM"]=="IND") & (df["PTS"]>=30)]` |
| Value in a list | `df$TEAM %in% c("IND","BOS")` | `df["TEAM"].isin(["IND","BOS"])` |
| NOT | `!(...)` | `~(...)` |
| Count matches | `sum(!(df$TEAM %in% teams))` | `(~df["TEAM"].isin(teams)).sum()` |
| Replace text | `gsub(" ", "", x)` | `s.str.replace(" ", "")` |
| Lowercase | `tolower(x)` | `s.str.lower()` |
| Text → date | `as.Date(x, format="%B %d, %Y")` | `pd.to_datetime(s, format="%B %d, %Y")` |

## Gotchas I hit
- In pandas, wrap **each** condition in parentheses when you combine them with `&` or `|`.
- R's `mean()` returns `NA` if there's a single missing value unless you pass `na.rm=TRUE`; pandas skips missing values automatically.
- Python numbers don't need quotes (`df["Year"] == 1988`); a value in quotes is a string, and the comparison silently matches nothing.
- R counts from 1, Python from 0, so `head()` row labels start at 0 in pandas.

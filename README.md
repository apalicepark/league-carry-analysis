# Who Really Carries? ADCs vs. Mid Laners in Pro League of Legends

by Alice Park

---

## Introduction

ADC vs. mid is one of the oldest debates in League of Legends: which role actually carries its team? In this project, I use the 2025 professional match data from [Oracle's Elixir](https://oracleselixir.com/tools/downloads), which covers 10,044 games from pro leagues around the world, to answer that question with data.

The raw dataset has **120,528 rows** (12 per game: one per player plus two team-summary rows) and 165 columns. 

**Question: Which role "carries" its team more often in professional League of Legends: ADCs (bot lane) or mid laners?**

For this project, I define a team's **carry** as the player who dealt the most damage to champions on their team in a game.

The columns most relevant to my question are:

| Column | Description |
|---|---|
| `gameid` | Unique ID for each game |
| `side` | Which side of the map the team played on (Blue or Red) |
| `position` | The player's role: `top`, `jng` (jungle), `mid`, `bot` (ADC), or `sup` (support) |
| `result` | Whether the player's team won (1) or lost (0) |
| `damagetochampions` | Total damage the player dealt to enemy champions |
| `damageshare` | The player's share of their team's total damage to champions |
| `earnedgoldshare` | The player's share of their team's earned gold |
| `total cs` | Total minions and monsters the player killed ("creep score") |
| `monsterkills` | Number of jungle monsters the player killed |
| `visionscore` | A score for how much vision the player provided (wards placed, wards cleared, etc.) |
| `kills`, `deaths`, `assists`, `teamkills` | The player's kills, deaths and assists, and their team's total kills |
| `golddiffat15` | The player's gold lead over their lane opponent at 15 minutes |
| `league` | The league the game was played in (e.g. LCK, LPL, LEC) |

---

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

1. **Kept only player rows.** Each game has 10 player rows and 2 team-summary rows (where `position` is `'team'`). My question is about individual roles, so I dropped the team rows, leaving **100,440 rows**.
2. **Kept only the columns I need**, since most of the 165 columns aren't relevant to my question.
3. **Converted 0/1 columns to booleans.** `result`, `playoffs` and `firstbloodkill` are stored as 0/1 but are really True/False.
4. **Converted `gamelength` from seconds to minutes** so it's easier to read and to compute per-minute stats.
5. **Added an `is_carry` column.** For each team in each game, the player whose `damagetochampions` equals the team's max is the carry. There are 2.0002 carries per game on average, since a handful of teams have an exact tie for most damage.

I didn't impute any missing values, since the columns I use for my main question (damage, gold, position) have no missing values.

Here are the first few rows of the cleaned DataFrame (showing a few of the most relevant columns):

| gameid           | side   | position   | champion   | result   |   damagetochampions |   damageshare |   earnedgoldshare | is_carry   |
|:-----------------|:-------|:-----------|:-----------|:---------|--------------------:|--------------:|------------------:|:-----------|
| LOLTMNT03_179647 | Blue   | top        | Gnar       | False    |               20156 |          0.40 |              0.29 | True       |
| LOLTMNT03_179647 | Blue   | jng        | Maokai     | False    |                4963 |          0.10 |              0.16 | False      |
| LOLTMNT03_179647 | Blue   | mid        | Hwei       | False    |               13952 |          0.28 |              0.22 | False      |
| LOLTMNT03_179647 | Blue   | bot        | Jinx       | False    |                6898 |          0.14 |              0.24 | False      |
| LOLTMNT03_179647 | Blue   | sup        | Leona      | False    |                4174 |          0.08 |              0.09 | False      |

### Univariate Analysis

<iframe
  src="assets/univariate-damageshare.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The distribution of damage share has two humps: a smaller one around 5–10% (mostly supports, who rarely deal much damage) and a bigger one around 15–30% for everyone else. An even split would be 20% per player, so players above that are doing more than their fair share of the team's damage.

### Bivariate Analysis

<iframe
  src="assets/bivariate-bot-mid.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Both distributions are roughly bell-shaped, but the ADC distribution is shifted a little to the right of mid's, so ADCs tend to deal a slightly bigger share of their team's damage.

<iframe
  src="assets/carry-by-role.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

This is the main plot for my question. On winning teams, the ADC is the top damage dealer **45.5%** of the time, compared to **32.0%** for the mid laner. Top laners carry 18.1% of the time, junglers 4.4%, and supports basically never.

### Interesting Aggregates

Average damage share and gold share by role, for losing and winning teams:

| position   |   damageshare (loss) |   damageshare (win) |   earnedgoldshare (loss) |   earnedgoldshare (win) |
|:-----------|---------------------:|--------------------:|-------------------------:|------------------------:|
| bot        |                0.266 |               0.274 |                    0.258 |                   0.256 |
| jng        |                0.163 |               0.171 |                    0.194 |                   0.199 |
| mid        |                0.26  |               0.255 |                    0.236 |                   0.23  |
| sup        |                0.083 |               0.078 |                    0.095 |                   0.105 |
| top        |                0.228 |               0.223 |                    0.217 |                   0.211 |

ADCs get the biggest share of both damage and gold, with mid laners close behind. One interesting detail: ADCs deal a bigger share of damage when their team **wins** (27.4% vs. 26.6%), while mid laners deal a slightly bigger share when their team **loses** (26.0% vs. 25.5%). That hints that a strong ADC matters a lot for winning.

---

## Assessment of Missingness

### NMAR Analysis

I think the ban columns (`ban1` through `ban5`) are likely **NMAR**. In pro drafts, each team gets 5 bans, but sometimes a team skips a ban on purpose, or the draft timer runs out before they lock one in. In those cases there's no champion to record, so the value is missing *because of what the value would have been* ("no ban"), not because of any other column in the dataset.

To make this missingness MAR, I'd want extra data about the draft itself, like whether a team intentionally skipped a ban or how much time was left on the draft timer when each ban happened.

### Missingness Dependency

`golddiffat15` (a player's gold lead over their lane opponent at 15 minutes) is missing for about **8%** of player rows. I tested whether its missingness depends on two other columns.

**Does it depend on `league`?** I used a permutation test with total variation distance (TVD) as my test statistic and a significance level of 0.05.

<iframe
  src="assets/missingness-league.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

| league   |   gd15 not missing |   gd15 missing |
|:---------|-------------------:|---------------:|
| LPL      |              0     |          0.982 |
| WLDs     |              0.009 |          0.015 |
| DCup     |              0.008 |          0.004 |
| AM       |              0.019 |          0     |
| ASI      |              0.005 |          0     |

<iframe
  src="assets/missingness-league-tvd.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed TVD was **0.987**, and none of the 500 shuffled TVDs came close, so the p-value is **0.0**. I reject the null: the missingness of `golddiffat15` **depends on `league`**. Almost all (98.2%) of the missing rows come from the LPL (China's league), which only has partial data available.

**Does it depend on `assists`?** This time my test statistic was the absolute difference in mean assists between rows where `golddiffat15` is missing and rows where it isn't.

<iframe
  src="assets/missingness-assists.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

<iframe
  src="assets/missingness-assists-diff.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed difference was only **0.050** assists, and the p-value was **0.413**, so I fail to reject the null. There's no evidence that the missingness depends on `assists`. That makes sense: the gold difference is missing because of which league's data is incomplete, not because of how a player performed.

---

## Hypothesis Testing

I looked at the **7,781 winning teams** whose carry was either the ADC or the mid laner.

- **Null Hypothesis:** The carry is equally likely to be the ADC or the mid laner (p = 0.5). Any difference is due to random chance.
- **Alternative Hypothesis:** The carry is more likely to be the ADC than the mid laner.
- **Test Statistic:** The proportion of these carries who are ADCs.
- **Significance Level:** 0.05

Under the null, each carry is like a fair coin flip between ADC and mid, so I simulated the test statistic 10,000 times by flipping a fair coin once per team. This is a good fit because my question is about *which* of two roles carries more often, and the null gives a clear probability model (50/50) to simulate from.

<iframe
  src="assets/hypothesis-test.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed proportion was **58.7%**, and none of the 10,000 simulations came anywhere close, so the p-value is **0.0**. I **reject the null hypothesis**. The data suggests that on winning teams, the carry is more likely to be the ADC than the mid laner. This doesn't *prove* ADCs are the better role, but the pattern would be very unlikely if both roles carried equally often.

---

## Framing a Prediction Problem

If roles really play differently, a model should be able to tell them apart just from a player's stats. So I'm predicting a player's **role** (`position`: top, jng, mid, bot, or sup) from their post-game stats. This is a **multiclass classification** problem.

- **Response variable:** `position`.
- **Time of prediction:** after the game ends, so all post-game stats (damage, gold, CS, vision, kills, etc.) are fair to use. I'm **not** using `champion`, because most champions are only played in one role, so it would basically give away the answer.
- **Metric:** accuracy. Every team has exactly one player per role, so the five classes are perfectly balanced (20% each), and no kind of mistake matters more than another. That makes accuracy a better fit than F1-score here.

I used a stratified 75/25 train/test split, so each role makes up 20% of both sets.

---

## Baseline Model

My baseline model is a **logistic regression** in a single sklearn `Pipeline`, with two features:

- `damageshare` (quantitative)
- `earnedgoldshare` (quantitative)

Both are quantitative, so I standardized them with `StandardScaler` and didn't need any categorical encoding.

The baseline gets **58.9%** test accuracy (and 59.2% train accuracy). That's much better than the 20% from random guessing, and it isn't overfitting, but I don't think it's good yet.

<iframe
  src="assets/baseline-cm.html"
  width="800"
  height="520"
  frameborder="0"
></iframe>

The confusion matrix shows supports are almost always predicted correctly, but mid laners often get predicted as ADCs, and top laners get confused with almost every role. Damage and gold alone aren't enough to tell those roles apart.

---

## Final Model

My baseline only looked at how *much* damage and gold a player got. For the final model, I added features that describe *how* each role actually plays:

**Features that compare a player to their own teammates:**
- `damagetakenshare`: share of the team's damage taken. Top laners are usually tanky frontliners who soak up damage, while ADCs try not to get hit at all.
- `csshare`: share of the team's CS. Laners farm the most, supports almost none.
- `wardshare`: share of the team's wards placed. Supports and junglers do most of the warding.

**Features created inside the pipeline with a `FunctionTransformer`:**
- `cs_per_min` and `vision_per_min`: CS and vision score divided by game length, so short and long games are comparable.
- `jungle_cs_share`: share of a player's CS that came from jungle monsters. Junglers farm almost only monsters.
- `kill_participation`: `(kills + assists) / teamkills`. Junglers, mids and supports roam and join fights more than top laners.

I also kept `damageshare`, `earnedgoldshare` and `damagetakenperminute`.

I switched to a **random forest**, since it can pick up non-linear patterns (like "low jungle CS share *and* high damage taken → top laner") that logistic regression can't. I didn't scale the features, since random forests split on thresholds and scaling wouldn't change anything. I tuned two hyperparameters with `GridSearchCV` (3-fold cross-validation on the training set):

|   max_depth |   n_estimators |   mean CV accuracy |
|------------:|---------------:|-------------------:|
|          10 |             50 |              0.83  |
|          10 |            100 |              0.831 |
|          15 |             50 |              0.835 |
|          15 |            100 |              0.835 |
|          20 |             50 |              0.833 |
|          20 |            100 |              0.835 |

The best combination was **`max_depth = 15`** and **`n_estimators = 100`**.

The final model gets **83.5%** test accuracy, up from **58.9%** for the baseline.

<iframe
  src="assets/final-cm.html"
  width="800"
  height="520"
  frameborder="0"
></iframe>

<iframe
  src="assets/feature-importances.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

- **Junglers and supports** are now predicted almost perfectly. `jungle_cs_share` (the most important feature) and `wardshare` give them away.
- **Top laners** went from being confused with everyone to 83% recall, mostly thanks to `damagetakenshare` and `csshare`.
- **Mid vs. ADC** is still the hardest part (57% and 78% recall). This lines up with my hypothesis test: both roles are the team's main damage dealers and farm about the same amount, so they're hard to tell apart from post-game stats alone.

Training accuracy (92.4%) is higher than test accuracy, so the model overfits a little, but the cross-validation scores were all close to the test score, so it generalizes well to unseen games.

---

## Fairness Analysis

Does my final model work equally well for **players on losing teams** and **players on winning teams**? Losing players usually have lower, messier stats, so I wanted to see if that makes their roles harder to predict.

- **Group X:** players on losing teams
- **Group Y:** players on winning teams
- **Evaluation metric:** accuracy
- **Null Hypothesis:** The model is fair. Its accuracy for losing and winning players is roughly the same, and any difference is due to random chance.
- **Alternative Hypothesis:** The model is unfair. Its accuracy is lower for players on losing teams.
- **Test Statistic:** accuracy for winning players − accuracy for losing players
- **Significance Level:** 0.05

<iframe
  src="assets/fairness.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The model's accuracy was **83.2%** for losing players and **83.9%** for winning players, a difference of 0.7 percentage points. After shuffling the win/loss labels 1,000 times, the p-value was **0.062**, which is above 0.05, so I **fail to reject the null**. There isn't enough evidence to say the model performs worse for players on losing teams. Since the p-value is close to 0.05, there might be a very small difference, but it would be too small to matter in practice.

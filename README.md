# Who Really Carries? ADCs vs. Mid Laners in Pro League of Legends

This is my final project for DSC 80 at UCSD. Using 2025 pro match data, I looked at which role "carries" in their team more often in League of Legends: ADCs or Mid laners. The project covers data cleaning and exploratory data analysis, missingness, a hypothesis test, a model that predicts a player's role from their post-game stats, and a fairness analysis of that model.

Author: Alice Park

## Introduction

### General Introduction

The dataset I used was the 2025 pro match data from [Oracle's Elixir](https://oracleselixir.com/tools/downloads), which contains information about 10,044 games from every major and minor league in 2025 for League of Legends. ADCs or Mid laners are both heavily involved and large damage dealing positions in League of Legends, and there is a long-running debate among players on which role "carries" the team more often. Because this data has detailed per-player stats (damage, gold, kills, CS), this will allow me to define "carrying" precisely and compare roles across thousands of games.

The central question of my project is: **Which role "carries" in their team more often in professional League of Legends: ADCs (Bot lane) or Mid laners?**

For the context of this project, I will define a team's **carry** as the player who dealt the most damage to champions on that team in a game.

### Introduction of Columns

The raw dataset has **120,528 rows** (12 per game: 10 players and 2 team summaries) and 165 columns. After keeping only player rows, excluding the team summaries, there are **100,440 rows**. The columns most relevant to my question are:

- `gameid`: Unique ID for each game.

- `side`: Which side of the map the team played on (Blue or Red).

- `position`: The player's role: `top`, `jng` (jungle), `mid`, `bot` (ADC), or `sup` (support).

- `result`: Whether the player's team won (1) or lost (0).

- `damagetochampions`: Total damage the player dealt to enemy champions.

- `damageshare`: The player's share of their team's total damage to champions.

- `earnedgoldshare`: The player's share of their team's earned gold.

- `total cs`: Total minions and monsters the player killed ("creep score").

- `monsterkills`: Number of jungle monsters the player killed.

- `visionscore`: A score for how much vision the player provided (wards placed, wards cleared, etc.).

- `kills`, `deaths`, `assists`, `teamkills`: The player's kills, deaths and assists, and their team's total kills.

- `golddiffat15`: The player's gold lead over their lane opponent at 15 minutes.

- `league`: The league the game was played in (e.g. LCK, LPL, LEC).

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Each game has 12 rows: 10 player rows (2 teams, 5 players in each team) and 2 team rows. The team rows have `'team'` in the `position` column and summarize the whole team's stats.

Since my question compares individual roles, I cleaned the data to only keep the player rows. I also only kept the relevant columns for my analysis that I'll actually use, as the full dataset has 165 columns, which is a lot.

In my dataset, a few columns (`result`, `playoffs` and `firstbloodkill`) are stored as 0 or 1, when they really mean True or False, so I converted them to booleans. I also converted `gamelength` from seconds to minutes for better readability.

Next I added an `is_carry` column. For each team in each game (`gameid` + `side`), the carry is the player whose `damagetochampions` equals the max on their team. As a sanity check, there are 2.0002 carries per game, since a handful of teams had an exact tie for most damage.

I didn't impute any missing values, since the columns I use for my main question (damage, gold and position) have no missing values.

Below is the head of my cleaned DataFrame, showing a few of the most relevant columns.

| gameid           | side   | position   | champion   | result   |   damagetochampions |   damageshare |   earnedgoldshare | is_carry   |
|:-----------------|:-------|:-----------|:-----------|:---------|--------------------:|--------------:|------------------:|:-----------|
| LOLTMNT03_179647 | Blue   | top        | Gnar       | False    |               20156 |          0.40 |              0.29 | True       |
| LOLTMNT03_179647 | Blue   | jng        | Maokai     | False    |                4963 |          0.10 |              0.16 | False      |
| LOLTMNT03_179647 | Blue   | mid        | Hwei       | False    |               13952 |          0.28 |              0.22 | False      |
| LOLTMNT03_179647 | Blue   | bot        | Jinx       | False    |                6898 |          0.14 |              0.24 | False      |
| LOLTMNT03_179647 | Blue   | sup        | Leona      | False    |                4174 |          0.08 |              0.09 | False      |

### Univariate Analysis

I first looked at the distribution of damage share across all players.

<iframe
  src="assets/univariate-damageshare.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

In the univariate analysis looking at the distribution of damage share across all players, we can observe 2 humps: 1 smaller hump around 5–10% (mainly composed of players who play support roles, who rarely deal much damage) and a bigger hump around 15–30% for everyone else. Because an even split of damage share would be 20% per player (dividing 100% by the 5 players/roles that exist per each team), the players above this metric are the players that are doing more than their fair share of the team's damage.

### Bivariate Analysis

Next, I compared the damage share of ADCs and mid laners.

<iframe
  src="assets/bivariate-bot-mid.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Both distributions are roughly bell-shaped, however we can see that the ADC distribution is shifted a little to the right of mid, suggesting that ADCs tend to deal a slightly bigger share of their team's damage than mid laners.

I also looked at which role was the carry on each winning team.

<iframe
  src="assets/carry-by-role.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

On winning teams, the ADC is the top damage dealer about **45%** of the time and the mid laner about **32%** of the time. Supports basically never are, which makes sense since that role isn't built for damage.

### Interesting Aggregates

Here is the average damage share and gold share for each role, split by whether the player's team lost or won.

| position   |   damageshare (loss) |   damageshare (win) |   earnedgoldshare (loss) |   earnedgoldshare (win) |
|:-----------|---------------------:|--------------------:|-------------------------:|------------------------:|
| bot        |                0.266 |               0.274 |                    0.258 |                   0.256 |
| jng        |                0.163 |               0.171 |                    0.194 |                   0.199 |
| mid        |                0.26  |               0.255 |                    0.236 |                   0.23  |
| sup        |                0.083 |               0.078 |                    0.095 |                   0.105 |
| top        |                0.228 |               0.223 |                    0.217 |                   0.211 |

For every role, players on winning teams have about the same damage share and gold share as players on losing teams, since shares always add up to 100% within a team. ADCs get the biggest share of both damage and gold, with mid close behind.

## Assessment of Missingness

### NMAR Analysis

I believe that the ban columns (`ban1` through `ban5`) are likely Not Missing At Random (NMAR). In professional League of Legends drafts, each team gets 5 bans, however sometimes a team skips a ban on purpose, or the draft timer runs out before a team member locks one in. In these cases, there are no champions to record, so the value is missing because of what the value would have been ("no ban"). The chance of a ban being missing depends on the ban itself, not on any other column we have.

To make this missingness Missing At Random (MAR) instead, I'd want extra data about the draft itself, such as whether a team intentionally skipped a ban or how much time was left on the draft timer when each ban happened.

### Missingness Dependency

Next I'm looking at `golddiffat15` (a player's gold lead over their lane opponent at 15 minutes), which is missing for about 8% of player rows. I tested whether its missingness depends on two other columns: `league` and `assists`. The significance level for both permutation tests is 0.05.

First, I ran a permutation test on `golddiffat15` and `league`, using the Total Variation Distance (TVD) between the two distributions of `league` as the test statistic.

**Null Hypothesis**: The distribution of `league` is the same whether or not `golddiffat15` is missing.

**Alternative Hypothesis**: The distribution of `league` is different when `golddiffat15` is missing.

Below is the observed distribution of `league` when `golddiffat15` is missing and not missing (showing the five leagues with the biggest share of missing rows).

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

After running the permutation test 500 times, the **observed statistic** was **0.987** and the **p-value** was **0.0**. The plot below shows the empirical distribution of the TVD for the test.

<iframe
  src="assets/missingness-league-tvd.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed TVD is way bigger than anything we got from shuffling, so the p-value is 0 and I **reject the null**. The missingness of `golddiffat15` **depends on `league`**, so it's MAR with respect to `league`. Looking at the table above, almost all of the missing rows come from the LPL (China's league), which only has partial data available.

The second permutation test was on `golddiffat15` and `assists`, using the absolute difference in mean `assists` between the missing and not missing groups as the test statistic.

**Null Hypothesis**: The mean number of assists is the same whether or not `golddiffat15` is missing.

**Alternative Hypothesis**: The mean number of assists is different when `golddiffat15` is missing.

Below is the observed distribution of `assists` when `golddiffat15` is missing and not missing.

<iframe
  src="assets/missingness-assists.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

| golddiffat15 missing   |   mean assists |   median assists |   rows |
|:-----------------------|---------------:|-----------------:|-------:|
| False                  |          7.511 |                7 |  92240 |
| True                   |          7.561 |                7 |   8200 |

After running the permutation test 1,000 times, the **observed statistic** was **0.050** and the **p-value** was **0.413**. The plot below shows the empirical distribution of the test statistic.

<iframe
  src="assets/missingness-assists-diff.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The p-value is above 0.05, so I **fail to reject the null**. There isn't evidence that the missingness of `golddiffat15` depends on `assists`. This makes sense: the gold difference is missing because of which league's data is incomplete, not because of how a player performed in the game.

## Hypothesis Testing

For my hypothesis test, I'm only looking at the **7,781 winning teams** whose carry was either the ADC or the mid laner.

**Null**: The carry is equally likely to be the ADC or the mid laner, and any difference we see is due to random chance.

**Alternative**: The carry is more likely to be the ADC than the mid laner.

**Test Statistic**: The proportion of these carries who are ADCs.

**Significance Level**: 0.05

Under the null, each carry is like a fair coin flip between ADC and mid, so I simulated the test statistic 10,000 times by flipping a fair coin once for each team.

Here is a histogram of the simulated test statistics, with the observed proportion in red:

<iframe
  src="assets/hypothesis-test.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed proportion was **58.7%**. None of the 10,000 simulations came close to the observed proportion, so the **p-value** is basically 0. This is less than 0.05, so I **reject the null hypothesis**. The data suggests that on winning teams, the carry is more likely to be the ADC than the mid laner. (This doesn't prove ADCs are "better"; it just means the pattern is very unlikely to happen by chance if both roles carried equally often.)

## Framing a Prediction Problem

I'm going to predict a player's **role** (`position`: top, jng, mid, bot, or sup) from their post-game stats. This is a **multiclass classification** problem, and my response variable is `position`. If roles really play differently (like my analysis above suggests), a model should be able to tell them apart just from how a player performed.

Below is the head of some of the columns I use for modeling:

| position   |   damageshare |   earnedgoldshare |   total cs |   monsterkills |   visionscore |   wardsplaced |   kills |   deaths |   assists |   teamkills |   gamelength |
|:-----------|--------------:|------------------:|-----------:|---------------:|--------------:|--------------:|--------:|---------:|----------:|------------:|-------------:|
| top        |          0.40 |              0.29 |        234 |              0 |            17 |             9 |       1 |        2 |         1 |           3 |        26.53 |
| jng        |          0.10 |              0.16 |        143 |            132 |            29 |             7 |       0 |        3 |         1 |           3 |        26.53 |
| mid        |          0.28 |              0.22 |        209 |              0 |            20 |            12 |       1 |        2 |         0 |           3 |        26.53 |
| bot        |          0.14 |              0.24 |        251 |             12 |            10 |             6 |       1 |        3 |         1 |           3 |        26.53 |
| sup        |          0.08 |              0.09 |         38 |              0 |            82 |            40 |       0 |        3 |         2 |           3 |        26.53 |

I split the data into 75% training data and 25% test data, stratified by `position` so each role is 20% of both the training and test sets.

At the time of prediction, the game is already over. Since I'm predicting after the game is over, all post-game stats are fair to use (damage share, gold share, CS, kills, deaths, assists, vision score, etc.). I'm **not** using `champion`, because most champions are only played in one role, so it would basically give away the answer.

For my metric, I'm using **accuracy**. Every team has exactly one player in each role, so the 5 classes are perfectly balanced (20% each), and there's no reason to care more about one kind of mistake than another.

## Baseline Model

For my baseline model, I'm using a **logistic regression** classifier with two features:

- `damageshare` (quantitative): the share of the team's damage to champions that the player dealt
- `earnedgoldshare` (quantitative): the share of the team's earned gold that the player got

Both features are quantitative, so I standardize them with `StandardScaler` (no categorical encoding is needed). I chose these two because my EDA showed that roles differ a lot in how much damage and gold they get (ADCs and mids get the most, supports get the least). Everything is in a single sklearn `Pipeline`.

The baseline model gets about **59% accuracy** on the test set (**58.9%**, with **59.2%** on the training set), which is a lot better than the 20% we'd get by guessing randomly. Training and test accuracy are almost the same, so the model isn't overfitting.

<iframe
  src="assets/baseline-cm.html"
  width="800"
  height="520"
  frameborder="0"
></iframe>

However, I don't think it's "good" yet. The confusion matrix shows it mixes up roles that have similar damage and gold shares. Supports are almost always predicted correctly (they have very low damage and gold shares), however **mid laners are often predicted as ADCs**, and **top laners get confused with almost every other role**. This hence points me to conclude that these 2 features are not enough to tell these roles apart.

## Final Model

My baseline mostly used how much damage and gold a player got. For the final model, I added features that describe how each role plays the game, based on what each role actually does.

**Features that compare a player to their own teammates** (computed within each team in each game):

- `damagetakenshare`: share of the team's damage taken. Top laners tend to be tanks that take on lots of damage, whereas ADCs are often "glass cannons" with low health points and try not to get hit at all.
- `csshare`: share of the team's CS (minions + monsters). Supports barely have any CS share.
- `wardshare`: share of the team's wards placed. Supports (and sometimes also junglers) do most of the warding.

**Features created inside the pipeline with a `FunctionTransformer`:**

- `cs_per_min` and `vision_per_min`: CS and vision score divided by game length, so long and short games are comparable.
- `jungle_cs_share`: share of a player's CS that came from jungle monsters. Junglers farm almost only monsters, so this should separate them almost perfectly.
- `kill_participation`: `(kills + assists) / teamkills`. Junglers, mids and supports roam and join fights more than top laners.

Other features I also kept are `damageshare`, `earnedgoldshare` and `damagetakenperminute`. All features are quantitative, so no encoding is needed, and I do not scale them in my analysis because random forests only split on thresholds, so scaling wouldn't change anything.

I will now use a **random forest**, because it can pick up non-linear patterns (such as "low jungle CS share and high damage taken suggests that it's a top laner") that logistic regression can't. I tuned two hyperparameters with `GridSearchCV`, using 3-fold cross-validation on the training set:

- `max_depth`: how deep each tree can grow. Too deep and the trees memorize the training data; too shallow and they underfit. I tried 10, 15 and 20.
- `n_estimators`: how many trees to average. More trees give more stable predictions but take longer to train. I tried 50 and 100.

|   max_depth |   n_estimators |   mean CV accuracy |
|------------:|---------------:|-------------------:|
|          10 |             50 |              0.83  |
|          10 |            100 |              0.831 |
|          15 |             50 |              0.835 |
|          15 |            100 |              0.835 |
|          20 |             50 |              0.833 |
|          20 |            100 |              0.835 |

The best hyperparameters were `max_depth = 15` and `n_estimators = 100`. The final model gets **83.5% accuracy** on the test set, up from **58.9%** for the baseline. This is a big jump from my initial model, and a lot can be attributed mainly to the new features.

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

**Junglers and supports** are now predicted almost perfectly (100% and 99.9% recall). `jungle_cs_share` and `wardshare` give them away, and `jungle_cs_share` is the most important feature in the model. **Top laners** went from being confused with everyone to 83% recall, mostly thanks to `damagetakenshare` and `csshare`. **Mid vs. ADC** still has a bit of confusion (57% and 78% recall). However, this actually lines up with my hypothesis test: both roles are the team's main damage dealers, farm about the same amount, and often play very similarly, so they're hard to tell apart from post-game stats alone.

Training accuracy (92.4%) is higher than test accuracy, so the model overfits a bit. However, the cross-validation scores for every hyperparameter combination were close to the test score (around 83–84%), so I'm confident it generalizes well to unseen games.

## Fairness Analysis

For my fairness analysis, I checked whether my final model works equally well for **players on winning teams** and **players on losing teams**. The question I'm trying to answer is: **"Does my model perform worse for players on losing teams than for players on winning teams?"** Losing players usually have lower, messier stats (less damage, less gold, more deaths), hence I wanted to conduct analysis and see whether this makes their roles harder to predict.

Group `X` is players on losing teams (`result == False`), and group `Y` is players on winning teams (`result == True`). My evaluation metric is accuracy (same as the rest of my modeling, since the 5 roles are balanced within each group), and the significance level is 0.05.

**Null Hypothesis**: The model is fair. Its accuracy for losing and winning players is roughly the same, and any difference is due to random chance.

**Alternative Hypothesis**: The model is unfair. Its accuracy is lower for players on losing teams than for players on winning teams.

**Test Statistic**: Accuracy for winning players minus accuracy for losing players.

<iframe
  src="assets/fairness.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The model's accuracy is about 83% for losing players (**83.2%**) and about 84% for winning players (**83.9%**), a difference of only 0.7 percentage points. After shuffling the win/loss labels 1,000 times, the p-value is **0.062**, which is above 0.05, so I **fail to reject the null hypothesis**. There isn't enough evidence to say the model performs worse for players on losing teams, so it looks fair across this split. (Since the p-value is close to 0.05, it's possible there's a very small difference, but it would be small enough not to matter in practice.)
# Who Really Carries? ADCs vs. Mid Laners in Pro League of Legends

This is my final project for DSC 80 at UCSD. I used 2025 pro match data to figure out which role carries its team more often in League of Legends: the ADC or the mid laner. The project goes through data cleaning and exploratory analysis, missingness, a hypothesis test, a model that predicts a player's role from their stats, and a fairness check on that model.

Author: Alice Park

## Introduction

### General Introduction

League of Legends (LoL) is a 5v5 online battle arena game made by Riot Games, and it's one of the biggest esports in the world. Each team has five players, and each player has a role: top, jungle, mid, bot (the ADC, or "attack damage carry"), and support.

The dataset I'm using comes from [Oracle's Elixir](https://oracleselixir.com/tools/downloads) and covers professional LoL matches played in 2025. It has detailed stats for every player and team in **10,044 games** from pro leagues all over the world.

ADC vs. mid is one of the oldest debates in League. Both roles are usually their team's main damage dealers, but people argue about which one actually wins games. So the central question of my project is: **Which role "carries" its team more often in professional League of Legends, ADCs or mid laners?**

For this project, I define a team's **carry** as the player who dealt the most damage to enemy champions on their team in that game.

### Introduction of Columns

The raw dataset has **120,528 rows** (12 per game: one per player plus two team summary rows) and 165 columns. These are the columns most relevant to my question:

- `gameid`: A unique ID for each game.

- `side`: Which side of the map the team played on, Blue or Red.

- `position`: The player's role: `top`, `jng` (jungle), `mid`, `bot` (ADC), or `sup` (support). Team summary rows have `team` here.

- `result`: Whether the player's team won (1) or lost (0).

- `damagetochampions`: Total damage the player dealt to enemy champions.

- `damageshare`: The player's share of their team's total damage to champions.

- `earnedgoldshare`: The player's share of their team's earned gold.

- `total cs`: Total minions and monsters the player killed (their "creep score").

- `monsterkills`: The number of jungle monsters the player killed. Junglers get almost all of these.

- `visionscore`: A score for how much vision the player provided, from placing and clearing wards.

- `wardsplaced`: The number of wards the player placed.

- `kills`, `deaths`, `assists`: The player's kills, deaths and assists.

- `teamkills`: The total number of kills by the player's team.

- `damagetakenperminute`: How much damage the player took per minute.

- `golddiffat15`: The player's gold lead over their lane opponent at 15 minutes.

- `league`: The league the game was played in (for example LCK, LPL or LEC).

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Each game in the dataset has 12 rows: 10 player rows (5 per team) and 2 team summary rows, where `position` is `team`. My question compares individual roles, so I only kept the player rows, which left **100,440 rows**. I also kept only the columns I actually use, since most of the 165 columns aren't related to my question.

A few columns (`result`, `playoffs` and `firstbloodkill`) are stored as 0/1 but are really True/False, so I converted them to booleans. I also converted `gamelength` from seconds to minutes, which makes it easier to read and to compute per-minute stats later.

Then I added an `is_carry` column. For each team in each game, the carry is the player whose `damagetochampions` matches the team's highest. As a sanity check, there are 2.0002 carries per game on average. It's slightly above 2 because a handful of teams had an exact tie for most damage.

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

I first looked at the distribution of damage share across every player in the dataset.

<iframe
  src="assets/univariate-damageshare.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The distribution has two humps: a smaller one around 5% to 10% (mostly supports, who rarely deal much damage) and a bigger one around 15% to 30% for everyone else. An even split would be 20% per player, so anyone above that is dealing more than their fair share of the team's damage.

### Bivariate Analysis

Next, I compared the damage share of ADCs and mid laners directly.

<iframe
  src="assets/bivariate-bot-mid.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Both distributions are roughly bell shaped, but the ADC distribution sits a little to the right of mid's, so ADCs tend to deal a slightly bigger share of their team's damage.

I also looked at which role was the carry on every winning team. This is the main plot for my question.

<iframe
  src="assets/carry-by-role.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

On winning teams, the ADC is the top damage dealer **45.5%** of the time, compared to **32.0%** for the mid laner. Top laners carry 18.1% of the time, junglers 4.4%, and supports basically never.

### Interesting Aggregates

Here is the average damage share and gold share for each role, split by whether the player's team lost or won.

| position   |   damageshare (loss) |   damageshare (win) |   earnedgoldshare (loss) |   earnedgoldshare (win) |
|:-----------|---------------------:|--------------------:|-------------------------:|------------------------:|
| bot        |                0.266 |               0.274 |                    0.258 |                   0.256 |
| jng        |                0.163 |               0.171 |                    0.194 |                   0.199 |
| mid        |                0.26  |               0.255 |                    0.236 |                   0.23  |
| sup        |                0.083 |               0.078 |                    0.095 |                   0.105 |
| top        |                0.228 |               0.223 |                    0.217 |                   0.211 |

ADCs get the biggest share of both damage and gold, with mid laners close behind. What I found interesting is that ADCs deal a bigger share of damage when their team **wins** (27.4% vs. 26.6%), while mid laners deal a slightly bigger share when their team **loses** (26.0% vs. 25.5%). That hints that a strong ADC matters a lot for winning.

## Assessment of Missingness

### NMAR Analysis

I believe the ban columns (`ban1`, `ban2`, `ban3`, `ban4` and `ban5`) are Not Missing At Random (NMAR). In pro drafts, each team gets 5 bans, but sometimes a team skips a ban on purpose, or the draft timer runs out before they lock one in. In those cases there's no champion to record, so the value is missing because of what the value itself would have been ("no ban"), not because of any other column in the dataset.

To make these columns Missing At Random (MAR), I'd want extra data about the draft itself, like a column showing whether a team intentionally skipped a ban, or how much time was left on the draft timer when each ban happened.

### Missingness Dependency

In this part, I tested whether the missingness of `golddiffat15` depends on other columns. `golddiffat15` is missing for about **8%** of player rows. The two columns I tested against are `league` and `assists`, and I used a significance level of 0.05 for both permutation tests.

First, I ran a permutation test on `golddiffat15` and `league`, using the Total Variation Distance (TVD) as the test statistic. The missingness of `golddiffat15` **does** depend on `league`.

**Null Hypothesis**: The distribution of `league` when `golddiffat15` is missing is the same as the distribution of `league` when `golddiffat15` is not missing.

**Alternative Hypothesis**: The distribution of `league` when `golddiffat15` is missing is NOT the same as the distribution of `league` when `golddiffat15` is not missing.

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

After running the permutation test 500 times, the **observed statistic** was **0.987**, and the **p-value** was **0.0**. The plot below shows the empirical distribution of the TVD for the test.

<iframe
  src="assets/missingness-league-tvd.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Since the p-value is less than 0.05, I reject the null hypothesis. The missingness of `golddiffat15` depends on `league`. Almost all (98.2%) of the missing rows come from the LPL (China's league), which only has partial data available.

The second permutation test was on `golddiffat15` and `assists`, using the absolute difference in mean assists as the test statistic. The missingness of `golddiffat15` does **not** depend on `assists`.

**Null Hypothesis**: The mean number of assists is the same whether or not `golddiffat15` is missing.

**Alternative Hypothesis**: The mean number of assists is NOT the same when `golddiffat15` is missing and when it isn't.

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

After running the permutation test 1,000 times, the **observed statistic** was **0.050**, and the **p-value** was **0.413**. The plot below shows the empirical distribution of the test statistic.

<iframe
  src="assets/missingness-assists-diff.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

Since the p-value is greater than 0.05, I fail to reject the null hypothesis. The missingness of `golddiffat15` does not depend on `assists`. That makes sense: the gold difference is missing because of which league's data is incomplete, and how a player performed in the game has nothing to do with it.

## Hypothesis Testing

In this test, I wanted to see whether the carry on winning teams is really more likely to be the ADC than the mid laner, or whether the gap in my bar chart could just be random chance. I only looked at the **7,781 winning teams** whose carry was either the ADC or the mid laner.

**Null**: The carry is equally likely to be the ADC or the mid laner (p = 0.5). Any difference is due to random chance.

**Alternative**: The carry is more likely to be the ADC than the mid laner.

**Test Statistic**: The proportion of these carries who are ADCs.

**Significance Level**: 5%

Under the null, each carry is like a fair coin flip between ADC and mid, so I simulated the test statistic 10,000 times by flipping a fair coin once for each team. This test fits my question because I'm asking which of two roles carries more often, and the null gives a clear 50/50 model to simulate from.

Here is a histogram of the simulated test statistics, with the observed value in red:

<iframe
  src="assets/hypothesis-test.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The observed proportion was **58.7%**, and none of the 10,000 simulations came anywhere close, so the **p-value** is **0.0** and I **reject** the null hypothesis. The data suggests that on winning teams, the carry is more likely to be the ADC than the mid laner. I can't say for sure that ADCs are the better role, but this pattern would be very unlikely if both roles carried equally often.

## Framing a Prediction Problem

The last section showed that ADCs and mid laners play differently enough to carry at different rates. That made me wonder how different all five roles are in terms of stats. In other words, can I tell what role someone played just by looking at their stats from the game?

So the **prediction problem** for my model is: **Can I predict a player's role (`position`) from their post-game stats?** There are five possible roles (top, jng, mid, bot and sup), so this is a **multiclass classification** problem, and my response variable is `position`.

Below is the head of some of the columns I use for modeling:

| position   |   damageshare |   earnedgoldshare |   total cs |   monsterkills |   visionscore |   wardsplaced |   kills |   deaths |   assists |   teamkills |   gamelength |
|:-----------|--------------:|------------------:|-----------:|---------------:|--------------:|--------------:|--------:|---------:|----------:|------------:|-------------:|
| top        |          0.40 |              0.29 |        234 |              0 |            17 |             9 |       1 |        2 |         1 |           3 |        26.53 |
| jng        |          0.10 |              0.16 |        143 |            132 |            29 |             7 |       0 |        3 |         1 |           3 |        26.53 |
| mid        |          0.28 |              0.22 |        209 |              0 |            20 |            12 |       1 |        2 |         0 |           3 |        26.53 |
| bot        |          0.14 |              0.24 |        251 |             12 |            10 |             6 |       1 |        3 |         1 |           3 |        26.53 |
| sup        |          0.08 |              0.09 |         38 |              0 |            82 |            40 |       0 |        3 |         2 |           3 |        26.53 |

I split the data into 75% training data and 25% test data, stratified by `position` so each role makes up 20% of both sets. I'm evaluating my models with **accuracy**. Every team has exactly one player in each role, so the five classes are perfectly balanced, and no kind of mistake matters more than another. That's why I didn't need F1-score here.

At the time of prediction, the game is already over, so I know all of a player's post-game stats: damage, gold, CS, vision, wards, kills, deaths, assists and game length. I'm **not** using `champion`, because most champions are only played in one role, so it would basically give away the answer.

## Baseline Model

For my baseline model, I used a Logistic Regression classifier with two features: `damageshare` and `earnedgoldshare`. Both are quantitative, so I standardized them with `StandardScaler` and didn't need any categorical encoding. I picked these two because my EDA showed that roles get very different shares of damage and gold, with ADCs and mids at the top and supports at the bottom. Everything is in a single sklearn `Pipeline`.

The baseline's accuracy is **58.9%** on the test data (and **59.2%** on the training data). That's much better than the 20% I'd get from random guessing, and since train and test accuracy are about the same, the model isn't overfitting. I still don't think it's good yet, though.

<iframe
  src="assets/baseline-cm.html"
  width="800"
  height="520"
  frameborder="0"
></iframe>

The confusion matrix shows that supports are almost always predicted correctly, but mid laners often get predicted as ADCs, and top laners get confused with almost every role. Damage and gold alone aren't enough to tell those roles apart.

## Final Model

My baseline only looked at how *much* damage and gold a player got. For my final model, I added features that describe *how* each role plays the game.

Three of the new features compare a player to their own teammates in the same game:

- `damagetakenshare`: the player's share of the team's damage taken. Top laners are usually tanky frontliners who soak up damage, while ADCs try not to get hit at all.
- `csshare`: the player's share of the team's CS. Laners farm the most and supports almost none.
- `wardshare`: the player's share of the team's wards placed. Supports and junglers do most of the warding.

The other four are created inside the pipeline with a `FunctionTransformer`:

- `cs_per_min` and `vision_per_min`: CS and vision score divided by game length, so short and long games are comparable.
- `jungle_cs_share`: the share of a player's CS that came from jungle monsters. Junglers farm almost only monsters.
- `kill_participation`: `(kills + assists) / teamkills`. Junglers, mids and supports roam and join fights more than top laners.

I also kept `damageshare`, `earnedgoldshare` and `damagetakenperminute` from before. All of the features are quantitative, so no encoding was needed.

For the model, I switched to a Random Forest Classifier, since it can pick up non-linear patterns that logistic regression can't, like a player with low jungle CS share *and* high damage taken most likely being a top laner. I didn't scale the features, because random forests split on thresholds and scaling wouldn't change anything. The two hyperparameters I tuned were the max depth of each tree and the number of estimators (trees). I used `GridSearchCV` with 3-fold cross-validation on the training set to test max depths of 10, 15 and 20, and 50 or 100 estimators.

|   max_depth |   n_estimators |   mean CV accuracy |
|------------:|---------------:|-------------------:|
|          10 |             50 |              0.83  |
|          10 |            100 |              0.831 |
|          15 |             50 |              0.835 |
|          15 |            100 |              0.835 |
|          20 |             50 |              0.833 |
|          20 |            100 |              0.835 |

The best combination was a max depth of **15** and **100** estimators.

The final model's accuracy is now **83.5%** on the test data, up from **58.9%** for the baseline.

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

Junglers and supports are now predicted almost perfectly, since `jungle_cs_share` (the most important feature) and `wardshare` give them away. Top laners went from being confused with everyone to 83% recall, mostly thanks to `damagetakenshare` and `csshare`. Mid vs. ADC is still the hardest pair (57% and 78% recall). That lines up with my hypothesis test: both roles are their team's main damage dealers and farm about the same amount, so they're hard to tell apart from post-game stats alone.

The training accuracy (92.4%) is higher than the test accuracy, so the model overfits a little. But the cross-validation scores were all close to the test score, so it still generalizes well to games it hasn't seen.

## Fairness Analysis

In this section, I checked whether my final model is fair across different groups. The question I'm trying to answer is: **"Does my model perform worse for players on losing teams than for players on winning teams?"** Losing players usually have lower, messier stats, so I wanted to see if that makes their roles harder to predict. To answer this, I ran a permutation test on the difference in accuracy between the two groups.

Group `X` is players on losing teams, and group `Y` is players on winning teams. My evaluation metric is accuracy, and the significance level is 0.05.

**Null Hypothesis**: My model is fair. Its accuracy for players on losing teams and players on winning teams is roughly the same, and any difference is due to random chance.

**Alternative Hypothesis**: My model is unfair. Its accuracy is lower for players on losing teams than for players on winning teams.

**Test Statistic**: The accuracy for players on winning teams minus the accuracy for players on losing teams.

<iframe
  src="assets/fairness.html"
  width="800"
  height="500"
  frameborder="0"
></iframe>

The model's accuracy was **83.2%** for players on losing teams and **83.9%** for players on winning teams, a difference of 0.7 percentage points. After shuffling the win/loss labels 1,000 times, the p-value I got is **0.062**, which is larger than the 0.05 significance level, so I **fail to reject** the null hypothesis. There isn't enough evidence to say my model performs worse for players on losing teams, so it appears to be fair across this split. Since the p-value is close to 0.05, there might be a very small difference, but it would be too small to matter in practice.

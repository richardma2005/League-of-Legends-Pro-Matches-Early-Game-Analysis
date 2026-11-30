# How Much Does the Early Game Affect the Results of Pro League of Legends Matches?
**By**: Richard Ma

## Introduction

League of Legends (LoL) is a popular Multiplayer Online Battle Arena (MOBA) game developed by Riot Games. It has millions of players worldwide playing daily and watching competitive games. With professional LoL players, such as Faker, becoming mainstream celebrities, it is natural that people are interested in the intricacies of the game and how it affects the outcome. This project uses Oracle's Elixir data on professional League of Legends matches from 2022, containing information on players and teams from 12,519 competitive matches. 
### The Question

When thinking about LoL professional matches and looking at the dataset, many questions come to mind:
- Does the blue side have an advantage (since they get first pick)?
- Which role carries the game more often? ADCs or mid laners?
- How often do teams that are behind in gold after the early game make a comeback?
- Do teams that take the first early-game objectives win more often?

The question that I chose to investigate is: **How much does the early game affect the results of professional League of Legends matches?**  Specifically, do teams that take early objectives first (such as first Herald or first tower) win more often, and can you predict the winner of a professional match just from knowing the state of the game 15 minutes into the match? This matters to any person who plays or watches competitive LoL games. This is because if the early game truly decides most matches, players and teams would know to prioritize early objectives, and viewers would have a better idea on who is more likely to win the match early on.

### A Closer Look at the Dataset

The raw dataset has **150,228 rows**. Each game has 12 rows: one for each of the 10 players and one team-summary row for each team. Since my question is about teams, I only use the team rows, leaving **25,038 rows** (two per game).

The columns relevant to my question are:
- `result`: This column tells us whether the team won the game (True) or lost (False).
- `side`: This column tells us which side of the map the team played on (Blue or Red).
- `league`: This column tells us the league or tournament the game was played in.
- `playoffs`: This column tells us whether the game was a playoff game or not.
- `gamelength`: This column tells us the length of the game in seconds.
- `firstblood`: This column tells us whether the team got the first kill of the game.
- `firstdragon`: This column tells us whether the team got the first kill on a dragon in the game.
- `firstherald`: This column tells us whether the team got the first kill on a Rift Herald.
- `firsttower`: This column tells us whether the team destroyed the first tower.
- `barons`: This column tells us the number of Barons the team killed.
- `golddiffat15`: This column tells us the team's gold minus the opponent's gold at 15 minutes.
- `xpdiffat15`: This column tells us the team's experience minus the opponent's experience at 15 minutes.
- `csdiffat15`: This column tells us the team's creep score (CS, total minions and monsters killed) minus the opponent's CS at 15 minutes.
- `killsat15`, `opp_killsat15`: These columns tell us the number of kills by the team and by the opponent at 15 minutes respectively.
- `goldat15`, `opp_goldat15`: These columns tell us the amount of gold the team and the opponent had at 15 minutes respectively.
- `datacompleteness`: This column tells us whether the game has complete data or only partial data (partial games don't have the 15-minute stats, which my prediction model relies on).

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning
For my cleaning, I did several things:

- I kept only the team rows and discarded all the player rows. My question is about teams and all the information that I need is already in the team rows, since team-level stats like `firstherald` are only recorded on the team-summary rows. The player rows would end up double counting statistics.
- I converted all the true/false columns to pandas nullable booleans so that missing values are kept as missing.
- I converted all the dates to pandas timestamps.
- I converted all the game lengths from seconds to minutes to be easier to read and analyze. 
- I marked all the rows that have complete data with True and all rows with partial data with False. I did this since about 15% of the games have partial data only, mainly because some leagues, like the LPL, don't report all the data. I only marked them and didn't fill in any missing values because I will be dealing with missingness in the Assessment of Missingness section.
- I kept only columns that would be relevant to answering my questions.
- I also kept the `barons` column to use in my missingness analysis.

These choices impacted the rest of my project. Using team rows means every game counts exactly twice where there is one row per team, which is why I later shuffle labels by game. The `complete` column determines which games can be used as only rows marked with complete contain 15-minute data that I use. Keeping partial games still lets me study missingness effectively. 

The head of my cleaned dataframe is shown below with a subset of the most relevant columns:

| gameid                | league   | side   | result   |   gamelength_min | firstblood   | firstherald   | firsttower   |   golddiffat15 | complete   |
|:----------------------|:---------|:-------|:---------|-----------------:|:-------------|:--------------|:-------------|---------------:|:-----------|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | False    |            28.55 | True         | True          | True         |            107 | True       |
| ESPORTSTMNT01_2690210 | LCKC     | Red    | True     |            28.55 | False        | False         | False        |           -107 | True       |
| ESPORTSTMNT01_2690219 | LCKC     | Blue   | False    |            35.23 | False        | True          | False        |          -1763 | True       |
| ESPORTSTMNT01_2690219 | LCKC     | Red    | True     |            35.23 | True         | False         | True         |           1763 | True       |
| 8401-8401_game_1      | LPL      | Blue   | True     |            22.75 | False        | nan          | True         |            nan | False      |

### Univariate Analysis

<iframe
  src="gamelength_histogram.html"
  width="100%"
  height="400"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>
The above histogram shows the distribution of game length in 2022 professional matches. The games are in minutes with one count per game. The histogram shows that most games last roughly 26-37 minutes, with a typical game being around 31 minutes long. Very short games (13 minutes) and very long games (60 minutes) are incredibly rare. The tail on this histogram is longer on the right side, meaning this is a bit right skewed. This shows that the few games that run longer than usual run much longer, while very short games are less extreme.

<iframe
  src="gold_lead_histogram.html"
  width="100%"
  height="400"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>
The above histogram shows the size of gold lead of the leading team (regardless of who's leading) at 15 minutes into the match. A bar at 0 means that they are equal in gold count, and a bar at 5k means that one team was ahead by 5,000 gold. The distribution we see is right-skewed. Most of the games were fairly close, where most leads were under 3,500 gold, and leads over 8,500 gold are rare. Since most games are close in gold difference at the 15-minute mark, even small gold leads could be a meaningful advantage. 
### Bivariate Analysis

<iframe
  src="first_objective_win_rates.html"
  width="800"
  height="400"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

The above bar chart shows the win rate of the teams that got each of the four first objectives vs. the teams that didn't. Naturally, because every game has one team that got the objective and one that didn't, each pair of bars adds up to 1. The blue bar is for the win rate of the team that got the first objective and orange bar is for the teams that didn't. This shows that securing any of the four first objectives correlates with winning more often. This doesn't prove causality as it could be that stronger teams are naturally better at taking first objectives than weaker teams. The gap is about 61% to 39% for first blood, 58% to 42% for first dragon, 58% to 42% for first herald, and 68% to 32% for first tower. One thing that stands out is that first tower has the largest gap and the gaps for first dragon and first herald are nearly identical. 

<iframe
  src="gold_difference_by_result.html"
  width="800"
  height="400"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

The above boxplot shows the distribution of gold difference at the 15-minute mark, split into winning and losing teams. We can see that the winners' median is about +1,500 gold and the losers' median is correspondingly behind. Because each game has one winner and loser, the gold differences of the two are just mirror images. The two boxes barely overlap so this shows that early gold difference could be a strong predictor for who wins the game. The winners' box sits almost entirely above 0, showing that the difference in gold is strongly associated with winning. The dots do show that some teams manage to win despite having a large gold deficit 15 minutes into the game. 

### Interesting Aggregates

Win rate by first Herald and first blood combination:

|                 |   No first blood |   First blood |
|:----------------|-----------------:|--------------:|
| No first Herald |             0.33 |          0.53 |
| First Herald    |             0.47 |          0.67 |

Number of team-games in each combination:

|                 |   No first blood |   First blood |
|:----------------|-----------------:|--------------:|
| No first Herald |             6021 |          4613 |
| First Herald    |             4625 |          6003 |

The first table shows the win rate by first herald and first blood combination. We can see that teams that neither got first blood nor first herald only won 33% of the games and the teams that got both first herald and first blood won 67% of the games. The teams that only got first blood but not first herald or first herald but not first blood ended up having win rates of 53% and 47% respectively. This suggests that when one team gets first blood and one team gets first herald, the team that got first blood wins slightly more. The second table is a count of the number of team games in each situation. We can see that each cell has over 4500 team-games, so we know that the win rates from above come from a decently large sample size. Moreover, we can see that more teams got either both of the first objectives or none of the first objectives. This suggests that teams that get first blood also tend to get first herald, which supports the idea that teams that get ahead early tend to keep taking objectives and getting even more ahead.  

## Assessment of Missingness

### NMAR Analysis

One column that could be NMAR would be ban5. This column describes a team's 5th banned champion in a match. For context each team is allowed to ban 5 champions before each match starts, totalling to 10. The missing values for ban5 are likely NMAR when previous bans (ban 1-4) are recorded. There are a few reasons on why this could be the case:
- A team timed out during the ban phase and missed a ban. In a competitive match, each team gets 30 seconds to pick a champion to ban. In such a high pressure environment it is highly plausible that a team just timed out and didn't ban a champion in time.
- A team was penalized in a way where a ban was made unavailable to them. This has happened in the past before where a team exploited an unintentional glitch and was penalized in this way as a result. 
- A team intentionally let the timer run out and didn't ban a 5th champion though this is rare. This could be because they wanted a champion to stay unbanned for their own use. 

In each of these three cases, the value is missing because the 5th ban doesn't exist. This means that whether the value is missing depends on the missing value itself rather than another column. This makes it NMAR. The data is missing because of the choice itself (no ban), which I wouldn't expect any column in this dataset to predict. This is only NMAR for the ban5 values that are missing when previous bans are recorded. There are 444 total missing values in ban5 but only 112 fit this. The other 332 are missing when all bans are missing. They are missing mostly for the LDL or DCup league, making this likely MAR (depending on league). Extra data that could make this MAR would be if I had data describing why each ban is missing (if it was skipped, accidentally timed out, or penalized). 

### Missingness Dependency

#### An Example of a Column That the Missingness of golddiffat15 Depends On

For this section, we will be looking at the missingness of golddiffat15. This column describes the difference in gold between two teams at the 15-minute mark in a competitive game. We can see that 15.1% of all values in this column are missing. From the permutation test, I use the TVD test statistic and I use the following hypotheses:
- **Null Hypothesis**: The distribution of league is the same whether or not golddiffat15 is missing.
- **Alternative Hypothesis**: The distribution of league is different when golddiffat15 is missing compared to when it is not missing. 

The observed TVD was 0.9926 and p-value was 0.0000 (none of the shuffles reached the observed TVD), which would be significant at the 0.05 significance level. Therefore we can reject the null hypothesis. The missingness of the column golddiffat15 is likely dependent on the column, league. This suggests that the mechanism for missingness is MAR. 

<iframe
  src="missingness_of_golddiffat15_for_each_league.html"
  width="100%"
  height="450"
  frameborder="0"
></iframe>

The above bar chart shows the distribution of leagues for rows where golddiffat15 is missing and when golddiffat15 is not missing. When golddiffat15 is missing, the rows that are missing are almost entirely from four different leagues: LDL (around 50%), LPL (around 42%), DCup and ASCI (both about 4%). When values are not missing in this column, the rows are spread across all the leagues (not including the four mentioned), with those four leagues not making an appearance at all. The remaining missing values belong to the WLDs league (0.7%), which is the World Championship with many leagues playing against each other. All of the missing values from WLDs belong to teams in the LPL league. Since the two groups are almost entirely different, TVD ends up being close to 1, which matches the permutation test that was performed above. This supports the idea that the missingness of golddiffat15 depends on which league the game was played in. 

#### An Example of a Column That the Missingness of golddiffat15 Doesn't Depend On

Here, I tested whether the missingness of golddiffat15 depends on the barons column (the number of barons that were killed by the team in each game). I used the absolute difference in mean baron kills between the missing and non-missing groups as my test statistic. I use the hypotheses:
- **Null Hypothesis**: The mean number of baron kills is the same whether golddiffat15 is missing or not.
- **Alternative Hypothesis**: The mean number of baron kills is different when golddiffat15 is missing compared to when it is not missing. 

Teams killed an average of 0.661 barons when golddiffat15 was missing and 0.676 when it was not missing. The observed value was 0.0144 and the p-value was 0.254. This p-value is above the significance level of 0.05, so I fail to reject the null hypothesis. This means that there is no evidence that the missingness of golddiffat15 is dependent on the barons column. This makes sense because the amount of barons killed in the game should not affect the missingness of the difference in gold by the 15-minute mark. As we saw above, it was dependent on which league the game was played in. 

## Hypothesis Testing

In this section, I will be doing a permutation test to determine whether the team that gets first herald wins the game more often. To do this, I will be using the proportion of games won by the first Herald team as the test statistic and the following hypotheses:
- **Null Hypothesis**: The team that gets first Herald wins the game just as often as the team that doesn't get first Herald. Any difference is due to random chance. 
- **Alternative Hypothesis**: The team that gets first Herald wins the game more often than the team that doesn't get first Herald. 

Since only one team in a game can get first Herald, I shuffled the first Herald label between the two teams within each game. This keeps the setup where exactly one team per game has first Herald, which shuffling across all rows would not. This test statistic fits the question directly: if first Herald didn't matter, the first Herald team should win about 50% of games.

Across 10,628 games, the team that got first Herald won 58.25% of the time. In 10,000 simulations, the simulated win rates only ranged from about 0.48 to 0.52, so none reached the observed value, giving a p-value below 0.0001.

<iframe
  src="first_herald_hypothesis_test_distribution.html"
  width="800"
  height="400"
  frameborder="0"
  style="display: block; margin: 0 auto;"
></iframe>

Since the p-value is well under 0.05 (at the 5% significance level), I reject the null hypothesis. The data suggests that the team that gets first Herald wins more often than chance would explain. This does not show causation, as the better team could simply be better at both taking first Herald and winning games.

## Framing a Prediction Problem

**Prediction Problem:** Whether a team wins the game using only information we know 15 minutes into the game.

**Problem Type:** Binary Classification

**Response Variable:** The column, result. I chose this because it connects to my work in the previous sections about first objectives very well. I want to know how important the first 15 minutes of each game is to the outcome. 

**Metric for Evaluation: Accuracy.** I chose accuracy because there are only 2 outcomes for each game where only 1 team can win and 1 team can lose, meaning that the number of wins equals the number of losses. Because the proportions are equal, accuracy wouldn't be misleading and would be a good metric. I chose this over F1 score because F1 score is more used for datasets with class imbalances. As we already discussed, the classes here are already perfectly balanced so there is no need. 

**Considerations to Time of Prediction:** For this, I can use the "at15" columns which are columns describing stats at the 15-minute mark. This includes columns like golddiff, xpdiff, csdiff, kills, opp_kills, gold, and opp_gold. I can also use side, league, playoffs, teamname, and date though it is debatable how useful some of those columns could be. Some columns that could be unusable are firsttower (mostly happens within the first 15 minutes but could also happen later), result (the thing I'm predicting), gamelength_min, and barons (spawns after 20 minutes). Additionally, firstdragon, firstblood, and firstherald could be unusable as although they do usually happen before 15 minutes, they may happen later in drawn out or slow games.

I will only use complete games since partial games don't have stats for the 15-minute mark.

## Baseline Model

For my baseline model, I use a decision tree classifier with a maximum depth of 3, which predicts whether a team wins the game only using two pieces of information available at the 15-minute mark of the game. The two features I use are:
- `golddiffat15` (quantitative): The numbers are left as it is, since scaling is not necessary for decision trees.
- `side` (nominal): This is which side the team is on (blue or red). I one-hot encoded it with drop=first, which turns it into a single 0/1 column, due to the second column being redundant. 

In total there is 1 quantitative feature, 1 nominal feature, and 0 ordinal features. All the steps that I perform are using a single sklearn pipeline. I made sure to limit the depth of the tree to 3 so it doesn't overfit by memorizing individual games. I used a 75/25 train/test split, splitting by game such that both teams' rows from a game are kept on the same split.

After fitting the model, the accuracy when predicting on the training set was 73.82% and the accuracy when predicting on the held-out testing set was a little higher at 75.49% accuracy. I think that as a baseline model, it is reasonable but still limited. It's far better than the 50% you would get from just guessing. The training and testing sets are very close in accuracy so it doesn't appear to be overfitting. The decision tree is essentially predicting teams to win if they are ahead in gold at the 15-minute mark as the teams ahead at the 15-minute mark won about 74% of the time (almost the same as the model's accuracy). Since the model ignores pretty much every other factor about the early game, such as kills, experience, and farming pace, there is still room to improve. 

## Final Model

For my final model, I chose to use a random forest classifier, which trains many decision trees on random samples of the data and combines their votes at the end. This was a natural next step to take with my base model being a decision tree. This usually makes the model more accurate and less likely to overfit. 

For the features, I kept `golddiffat15` and `side` from the baseline (with the same processing) and added:
- `kill_diff15`: This is an engineered feature that is calculated by subtracting the opponent's kills from your own kills at 15 minutes. This can be helpful as although we have gold, it doesn't tell us anything about which team has been winning more fights. 
- `gold_share15`: This is an engineered feature that is the amount of gold a team has relative to the total amount of gold across both teams at 15 minutes. This gives us a better idea of how well a team is doing in gold relative to that specific game. For example, a 2,000 gold lead would be more impactful in low gold game than in a high gold game.
- `xpdiffat15` and `csdiffat15`: The XP difference determines the levels of champions and CS difference shows how many minions and monsters a team kills, essentially giving us information about lane control. Both of these statistics are not covered by gold difference alone.
- `league`: Some leagues may differ in their play style and how often early leads turn into wins. This can give us additional information on how the model should predict. I one-hot encoded this feature.

All the steps that I perform are using a single sklearn pipeline. I didn't scale any of the features, since that has no effect on decision trees. For hyperparameters, I tuned (via GridSearchCV):
- `max_depth`: How deep can the tree go, so that overfitting does not become a problem.
- `min_samples_leaf`: The minimum number of team-games at the end of each branch, so that the tree doesn't try to fit many small and noisy groups.
- `n_estimators`: The number of trees. Although more trees can be more stable in their predictions, it takes a longer time to train.

I chose these hyperparameters using a 5-fold cross-validation on the training set only, so that information does not leak. I also split by game to make sure the games stay together. This is completely comparable to the baseline model as they used the same train and test sets. 

After optimizing the hyperparameters via GridSearchCV, the best hyperparameters were `max_depth=None`, `min_samples_leaf=30`, and `n_estimators=100`. The cross-validation accuracy ended up being 74.4%. The table below describes the results of this model:

| Model | Train accuracy | Test accuracy |
|:--|--:|--:|
| Baseline (decision tree, depth 3) | 73.8% | 75.5% |
| Final (random forest) | 75.0% | 76.1% |

The final model improves the test accuracy by about 0.6% (additive) with the train and test accuracy remaining close, so it doesn't appear to be overfitting. The improvement is fairly modest because the new features have overlap with gold difference. Kills, CS, and XP all generate or are related to gold, so `golddiffat15` already has some of their information to begin with. Another reason is that a lot of the defining moments for each game happen after the early game ends at around 15 minutes, such as Baron kills and comebacks. 

<iframe
  src="confusion_matrix.html"
  width="800"
  height="400"
  frameborder="0"
></iframe>

The confusion matrix above shows that the model predicted 2,011 losses and 2,032 wins correctly. As for the mistakes, it predicted 647 wins (that were actually losses) and 626 losses (that were actually wins), almost an even split. Since the two kinds of errors are almost evenly split, the model isn't biased towards predicting a certain outcome. The errors are mostly because of comebacks or throws, or because of information that is only available after 15 minutes into the game. 

## Fairness Analysis

For my fairness analysis, I will be doing a permutation test between two groups:
- Group X: Playoff games
- Group Y: Regular-season games

I chose these two groups in particular because playoff games are usually played between more evenly matched teams, and with higher stakes. This means that early leads might be less reliable in playoff games. I will be running this analysis using accuracy as the evaluation metric as the classes are balanced. I will be using absolute difference in accuracy as my test statistic. My hypotheses are:
- **Null Hypothesis**: The model is fair and the accuracy on playoff and regular-season games is roughly the same where any difference is due to random chance. 
- **Alternative Hypothesis**: The model is unfair and the accuracy on playoff and regular-season games differs.

<iframe
  src="fairness_analysis.html"
  width="800"
  height="400"
  frameborder="0"
></iframe>

The model was 74.90% accurate in playoff games and 76.33% accurate in regular-season games, with an observed accuracy gap of 0.0143. The resulting p-value is 0.5115. At the 5% significance level, we fail to reject the null hypothesis, meaning that there is insufficient evidence that the model is unfair. As a note, when I conducted this analysis, I shuffled the playoff label between games, not rows. This is because both team rows of a game share a playoff status, meaning that their predictions are linked. 

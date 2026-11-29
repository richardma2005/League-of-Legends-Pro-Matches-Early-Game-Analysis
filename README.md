# How Much Does the Early Game Affect the Results of Pro League of Legends Matches?
**By**: Richard Ma

## Introduction

League of Legends (LoL) is a popular Multiplayer Online Battle Arena (MOBA) game developed by Riot Games. It has millions of players worldwide playing daily and watching competitive games. With professional LoL players, such as Faker, becoming mainstream celebrities, it is natural that people are interested in the intricacies of the game and how it affects the outcome. This project uses Oracle's Elixir data on professional League of Legends matches from 2022, containing information on players and teams from 12,519 (150228 rows of data) competitive LoL matches. 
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
- I kept only the team rows and discarded all the player rows. My question is about teams and all the information that I need is already in the team rows, since team-level stats like firstherald are only recorded on the team-summary rows. The player rows would end up double counting statistics.
- I converted all the true/false columns to pandas nullable booleans so that missing values are kept as missing.
- I converted all the dates to pandas timestamps.
- I converted all the game lengths from seconds to minutes to be easier to read and analyze. 
- I marked all the rows that have complete data with True and all rows with partial data with False. I did this since about 15% of the games have partial data only, mainly because some leagues, like the LPL, don't report all the data. I only marked them and didn't fill in any missing values because I will be dealing with missingness in the Assessment of Missingness section.- I kept only columns that would be relevant to answering my questions.
- I also kept the barons column to use in my missingness analysis.

The head of my cleaned dataframe is shown below with a subset of the most relevant columns:

| gameid                | league   | side   | result   |   gamelength_min | firstblood   | firstherald   | firsttower   |   golddiffat15 | complete   |
|:----------------------|:---------|:-------|:---------|-----------------:|:-------------|:--------------|:-------------|---------------:|:-----------|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | False    |            28.55 | True         | True          | True         |            107 | True       |
| ESPORTSTMNT01_2690210 | LCKC     | Red    | True     |            28.55 | False        | False         | False        |           -107 | True       |
| ESPORTSTMNT01_2690219 | LCKC     | Blue   | False    |            35.23 | False        | True          | False        |          -1763 | True       |
| ESPORTSTMNT01_2690219 | LCKC     | Red    | True     |            35.23 | True         | False         | True         |           1763 | True       |
| 8401-8401_game_1      | LPL      | Blue   | True     |            22.75 | False        | <NA>          | True         |            nan | False      |

### Univariate Analysis

<iframe
  src="gamelength_histogram.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
The above histogram shows the distribution of game length in 2022 professional matches. The games are in minutes with one count per game. The histogram shows that most games last roughly 26-37 minutes, with a typical game being around 31 minutes long. Very short games (13 minutes) and very long games (60 minutes) are incredibly rare. The tail on this histogram is longer on the right side, meaning this is a bit right skewed. This shows that the few games that run longer than usual run much longer, while very short games are less extreme.

<iframe
  src="gold_lead_histogram.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
The above histogram shows the size of gold lead of the leading team (regardless of who's leading) at 15 minutes into the match. A bar at 0 means that they are equal in gold count, and a bar at 5k means that one team was ahead by 5,000 gold. The distribution we see is right-skewed. Most of the games were fairly close, where most leads were under 3,500 gold, and leads over 8,500 gold are rare. Since most games are close in gold difference at the 15 minute mark, even small gold leads could be a meaningful advantage. 
### Bivariate Analysis




## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis

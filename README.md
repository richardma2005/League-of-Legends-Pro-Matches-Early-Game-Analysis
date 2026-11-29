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

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis

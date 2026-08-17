# NBA Game Predictor

I wanted to see if I could predict NBA game outcomes using just each 
team's recent form — no lineups, no injury reports, just how they've 
been playing over their last 10 games.

## The data

I used https://www.kaggle.com/datasets/eoinamoore/historical-nba-data-and-player-box-scores 
with box scores from 1947 to today. I only kept games from 2005 
onward since stat tracking gets spotty before that, and the way the 
game's played has changed a lot anyway. That left about 29,750 games.

## How it works

For every game, I calculated each team's rolling average over their 
previous 10 games — points scored, points allowed, shooting %, 
rebounds, assists, turnovers, and win rate. The important part: I 
only used games that happened *before* the one I'm predicting, so 
the model never gets to "see the future." 

I trained on the older 80% of games and tested on the most recent 
20%, split by date instead of randomly — since in real life you'd 
only ever have past data to predict future games.

## Results

Home teams win about 55.6% of games no matter what, just from home 
court advantage. That's the number to beat.

- Logistic Regression: **62.6%**
- Random Forest: 60.6%

I actually expected Random Forest to win, but logistic regression 
did better. My guess is the relationships here are pretty linear — 
a team on a winning streak is just straightforwardly more likely to 
win the next one, no complicated interactions needed for the model 
to find.

## What actually mattered

Recent win rate blew everything else out of the water — way more 
predictive than shooting %, rebounds, or turnovers. Which honestly 
makes sense: "are they winning right now" captures a lot of stuff 
(momentum, health, matchups) that individual stats don't.

## Limitations

This only works for near-term predictions. It's using a team's last 
10 games, so it's really answering "if these two teams played each 
other this week" — not six months from now, since rosters and form 
change too much.

## Running it

Open `nba_prediction.ipynb` in Colab, add your own Kaggle API key, 
run all cells.

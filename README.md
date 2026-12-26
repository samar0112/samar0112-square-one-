# samar0112-square-one-
**data cleaning:**
In the first step i created a mapping of all the formats of results and time control to a single useful name.
Also i dropped the rows in which either of white or black elo was out of range (100-3500) since it is the value we are predicting we can't replace it using median.
And for cleaning of moves column i took the data from the played moves string (moves_uci and moves_san) and converting string to list of moves.
And to decide the winner i considered that the side which played the last move is the winner (for the missing ones).
 
**feature engineering:**
For feature engg part first i used the basic criterions like number of moves, castling, number of checks, captures happened in opening game middle game and end game (good rated players generally dont trade much in opening).
I also took a count of how many checks are given by a particular side as check ratio and similar for capture rates (opening captures correlate negatively with Elo, about -0.13, and castling positively, about +0.25).
Also i included the fact that if a same piece is returned to its exact position that it was earlier than its bad for the positional advantage.
I took a starting pos as a token to find average elo of those game starting with particular moves (comparing 2,4,6th pos moves) and if like there are only 3 games with the same starting pos then i took it in a general one and compared them in general as 3 games aren't enough to predict anything.
I used chess lib to analyze forks produced and missed checkmate in one (but it didn't affect MAE much) and pieces lost without compensation

The main step was target encoding: for the opening (first 2, 4, 6 moves), for each move at each position (in any part of the game), for the moves each side played, and for move pairs, I computed the average Elo of training games containing them (it brought MAE down from about 195 to 177)

**model used**
scikit-learn's GradientBoostingRegressor, with 200 trees, depth 4, learning rate 0.08 and subsample 0.7.
I also tried certain other models (like liner regression gave me MAE of about 226) and tried stacking linear regression with random forest and gradient boosting but it added very little and took about 25 min also the model gave a 0.88 weight to gradient boosting so i dropped that idea.
I tried adaboost also but gave a MAE of about 220,decision tree 211,histogram gradient boosting.
And lightGBM,CatBoost and XG Boost gave similar results as gradient boosting regressor. 

**validation**
I used a 80 20 split
Also since both the player's elo are generally correlate i used an avg of both the predicted elo of black and white to reduce noise(the two ratings are 98% correlated with a typical gap of 27 elo so predicting one value for both looses little)
Each training game's encodings are computed from the other four folds (5-fold, out-of-fold), so no game sees its own Elo, and validation and test games use all the training games. This is why my validation score can be trusted

**some results**
Validation MAE 176.1 (White) and 175.9 (Black),
Average Elo is about 1,302 in every time-control group
The chess feature contributed very little but was taking about 20 min of run time so i have kept it optional in the first cell

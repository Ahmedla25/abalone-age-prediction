# Abalone Age Prediction (PyCaret 4.0)

Final project, Project 3 (regression). 
Made by Laiba Ahmed.

**Video presentation:** (https://youtu.be/-9hs0oiw0WE)

## Abstract
This project predicts the age of abalone from their physical measurements. Age is normally found by cutting the shell and counting the growth rings, which is slow, so this project tests whether easily measured features such as length and weight can estimate it instead. The UCI Abalone dataset (4,177 samples) was used, and models were built and compared with PyCaret 4.0. The target was age (rings + 1.5). The rings column was removed from the features to avoid target leakage, and sex was one-hot encoded. Nineteen regression models were compared using 10-fold cross-validation and a 70/30 train and test split. Gradient Boosting performed best, with a cross-validated R² of 0.554 and RMSE of 2.15 years, and on the unseen test set an R² of 0.536, RMSE of 2.18 and MAE of 1.51 years. Linear models reached an R² of about 0.52. Shell weight and shucked weight were the most important features. Overall, the physical measurements explain only about half of the variation in age, because abalone of different ages are very similar in size.

## Results
| Model | CV R² | CV RMSE | Hold-out R² | Hold-out RMSE | Hold-out MAE |
|---|---|---|---|---|---|
| Gradient Boosting Regressor | 0.554 | 2.15 | 0.536 | 2.18 | 1.51 |

## Files
- `Abalone_Regression_PyCaret.ipynb`: the full notebook
- `abalone.zip`: the UCI Abalone dataset (Nash et al., 1994)

## How to run
Open the notebook in Google Colab, upload `abalone.zip`, and run the cells in order. The install cell only needs to run once, followed by a session restart.

## License
MIT

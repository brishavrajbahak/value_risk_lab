5-Fold  CV on RF

same random forerst model 

encoder fits the model in each fold wth its own trainig rows

cv setup

nsplits->5 shuffle = True , random_state=42

each car is scored once and used for fitting in another rounds

## Fold scores
| Fold | MAE | RMSE |
|------|-----|------|
| 1 | 1.14 | 1.92 |
| 2 | 1.84 | 4.48 |
| 3 | 1.35 | 2.33 |
| 4 | 1.86 | 2.70 |
| 5 | 1.63 | 2.57 |

## Summary
- Mean MAE = 1.56, sample SD of the five MAEs = 0.31
- Mean RMSE = 2.80, sample SD of the five RMSEs = 0.98
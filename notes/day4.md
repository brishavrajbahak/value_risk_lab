Bootstrap 95% CI on Random Forest

made honest random forest model on the car data

test MAE-> 1.43 lakhs
test RMSE ->2.69

builted bootstrap with 1000 boots

builted absolute errors 
 resampled 91 errors with replacement in 1000 boots 

 each resample -> one MAE

 95% CI = 2.5th and 97.5th percentiles of 1000 MAE's

 seed -> 42

 point MAE -> 1.43

 95% bootstrap CI for MAE -> 1.02 to 1.88

 n_test = 91, n_boot = 1000

 
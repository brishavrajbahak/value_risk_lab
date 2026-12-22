# Value + Risk Lab — report

## Question
Cars: predict Selling_Price, in lakhs, from facts known on a listing.
Telco: flag customers who churn. Judge that with precision and recall, not accuracy alone.

## Data and split
Cars: 301 rows. Random 70/30 split, random_state=42 (210 train, 91 test).
Telco: stratified 70/30 on Churn, random_state=42. Test set 2,110 rows. About 27% churn in the test set.
Encoders and the scaler were fit on train rows only, then applied to test.

Selling_Price is right-skewed (mean about 4.6, max 35). MAE is the main cars score because it does not square the expensive misses. RMSE is reported next to it.

## Columns rejected
- Present_Price: leakage. It is another price of the same car, not a fact you would use to predict the sale in an honest setting. With it in the forest, test RMSE fell to about 1.26 and MAE to about 0.69, and that column took about 0.90 of the importance. That drop is the leak, not a better model.
- Car_Name: too many rare names for 301 rows.
- customerID: an identifier, not a cause of churn.

Legal cars features: Year, Kms_Driven, Fuel_Type, Seller_Type, Transmission, Owner.

## Cars scores
Median baseline on the test set: MAE about 1.90, RMSE about 3.62.
Honest random forest (200 trees, min_samples_leaf=2, seed 42), one 30% holdout: test MAE about 1.43, RMSE about 2.69.
Bootstrap of that test MAE, 95% interval: about 1.03 to 1.88. That interval is uncertainty of one test-set average, not a range for one car.

5-fold CV, shuffle, seed 42, encoder refit inside each fold:

| Fold | MAE | RMSE |
|------|-----|------|
| 1 | 1.14 | 1.92 |
| 2 | 1.84 | 4.48 |
| 3 | 1.35 | 2.33 |
| 4 | 1.86 | 2.70 |
| 5 | 1.63 | 2.57 |
| Mean | 1.56 | 2.80 |
| SD of the five scores | 0.31 | 0.98 |

The single-split MAE 1.43 sits inside 1.14–1.86, on the good side. A fair summary is about 1.6 lakhs typical MAE, moving about 0.3 lakhs when the hidden fifth changes. Fold 2’s RMSE of 4.48 is a few expensive misses, squared. The model did not break.

## Telco scores
Always predict No (majority): accuracy about 0.73, precision 0, recall 0. Every churner is missed.
Logistic regression, one-hot categories (drop first), numeric columns scaled, fit on train only:

- Accuracy 0.806
- Precision 0.658
- Recall 0.565
- Confusion matrix on the test set: [[1384, 165], [244, 317]]
  Rows are actual No, Yes. Columns are predicted No, Yes.

Accuracy rose only a little over the majority rule. Recall went from 0 to 0.57. Of the customers predicted to churn, about two thirds did.

## Contract and churn
Chi-square test of independence, Contract by Churn: chi-square about 1179.5, df = 2, p far below 0.05. Reject independence.
Month-to-month customers churn much more often than two-year customers. That is an association in this table. It does not show that the contract causes the churn.

## What this does not claim
- The cars error is not a guarantee for next year’s listings. Bootstrap and cross-validation both reuse this file.
- The bootstrap interval is not a prediction interval for one car.
- Failing to use Present_Price is intentional. The lower error with that column is not the result to ship.
- A rejected null for Contract and Churn is not a causal claim.
- The logistic model’s accuracy is not evidence that it finds churners. The recall is.
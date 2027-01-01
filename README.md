# House Price Prediction 🏠

A machine learning project that predicts house prices using Python and scikit-learn.

## Dataset
California Housing: 20,640 districts, 8 input features.

> Note: the data is from the 1990 census. This is an educational project.

## Steps
1. Explore the data and check for missing values
2. Analyze correlations between features
3. Split the data (80% training / 20% testing)
4. Train two algorithms and compare the resulting models
5. Sanity-check the model and save it

## Results

| Model | R2 | MAE |
|---|---|---|
| Linear Regression | 0.576 | 0.533 |
| Random Forest | 0.805 | 0.328 |

The most influential feature is the median income of the district (`MedInc`).

## Future Improvements
- Handle outliers (for example, very high values in `AveRooms` and `AveOccup`)
- Try stronger models such as XGBoost
- Apply the same pipeline to a local real estate dataset

## How to run
Open the notebook in Google Colab and run the cells in order.

## Tools
Python · pandas · scikit-learn · matplotlib · seaborn

<div dir="rtl">

## ملخص بالعربية

مشروع تعليمي للتنبؤ بأسعار المنازل باستخدام Python وscikit-learn،
قارنت فيه بين الانحدار الخطي والغابة العشوائية.

</div>

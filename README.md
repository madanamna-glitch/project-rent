# project rent



our aims to predict property rental prices in Bahrain using machine learning regression models.

we prepare the dataset, explore the data, build regression models, and evaluate their performance in predicting property rental prices.



1\. Data Cleaning and Preparation



Examining the dataset structure, data types, and statistical summaries.



Identifying missing values and calculating their percentages.



Removing columns with a high percentage of missing values.



Replacing missing numerical values with the median.



Replacing missing categorical values with "Unknown".



Removing unnecessary columns that were not suitable for prediction.



Preparing both training and testing datasets.



2\. Exploratory Data Analysis (EDA)



Exploring numerical and categorical features.



Examining unique values and feature distributions.



Reviewing the dataset structure and identifying potential issues before modeling.



3\. Data Preprocessing



Separating the features (X) from the target variable (rent).



Splitting the training data into training and testing sets (80/20).



Applying One-Hot Encoding to categorical features.



Applying StandardScaler to numerical features where required.



Using pipelines and ColumnTransformer to organize preprocessing and modeling steps.



4\. Machine Learning Models



The following regression models were implemented and evaluated:



Linear Regression



Random Forest Regressor



Gradient Boosting Regressor



Hyperparameter tuning was performed using RandomizedSearchCV, with K-Fold Cross-Validation to identify suitable model parameters.



5\. Model Evaluation



The models were evaluated using the following regression metrics:



R² Score: Measures how well the model explains the variation in rental prices.



MAE (Mean Absolute Error): Measures the average absolute difference between actual and predicted rental prices.



RMSE (Root Mean Squared Error): Measures prediction errors while giving larger errors more weight.


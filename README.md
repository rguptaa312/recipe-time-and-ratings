# Recipe Time and Ratings
## by - Rakshan Guptaa (rguptaa@ucsd.edu)

___

## Introduction

Do recipes which take more than 30 minutes have different average user ratings from the recipes which take 30 minutes or less

People tend to spend on recipes expecting a better result. I decided to test whether longer preparation times are associated with high user ratings, and also test whether the characteristics for a specific recipe can help predict those ratings.

The dataset I chose has 83,782 recipes and 731,927 interactions.

___

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Since I started with separate tables containing recipes and user interactions, I left-joined the recipes table with the interactions table using the recipe IDs. This preserved all of the recipes, including the recipes without matching interactions. I then converted the recipe dates and interaction dates to datetime values. I also removed surrounding whitespace from recipe names and descriptions and replaced empty strings with missing values. I also replaced ratings of 0 with missing values because 0 is an unavailable rating instead of being a rating on the 1-5 scale and including these values would lower the average ratings.

Next, I calculated the mean of the remaining ratings for each recipe and added it back to the recipes table as average_rating. The resulting table has one row for each recipe hence ensuring that each recipe has an equal weight during the analysis.

I retained the recipes without an average rating for the missingness analysis but excluded them from analyses requiring ratings. I also excluded the recipes which had 0 minutes of preparation time from the preparation time analysis. I also kept unusually large positive preparation times because recipes can include long resting, chilling, or fermentation periods. However, reported preparation times could also have errors, which is a limitation of the data.

The table shows the first five rows of the cleaned data:

| Recipe ID | Recipe name | Minutes | Steps | Ingredients | Average rating |
|---|---|---:|---:|---:|---:|
| 333281 | 1 brownies in the world best ever | 40 | 10 | 9 | 4.0 |
| 453467 | 1 in canada chocolate chip cookies | 45 | 12 | 11 | 5.0 |
| 306168 | 412 broccoli casserole | 40 | 6 | 9 | 5.0 |
| 286009 | millionaire pound cake | 120 | 7 | 7 | 5.0 |
| 475785 | 2000 meatloaf | 90 | 17 | 13 | 5.0 |

### Univariate Analysis

I examined the distribution of average recipe ratings to understand how users generally rate recipes.

<iframe src = "Avg-recipe-rating.html" title = "Distribution of Average Recipe Ratings" width = "590" height = "520" frameborder="0" ></iframe>

Average ratings are concentrated near five stars, with a mean of approximately 4.6 and a median of 5. This shows that high ratings are common in the dataset.

### Bivariate Analysis

To investigate the relationship between preparation time and ratings, I divided recipes into two groups: recipes taking 30 minutes or less and recipes taking more than 30 minutes.

<iframe src="ratings-by-time.html" title="Average ratings by preparation time" width="590" height="520" frameborder="0" ></iframe>

Both groups have a median rating of 5 stars, and their rating distributions overlap substantially. Recipes taking 30 minutes or less have a slightly higher mean rating, hence suggesting that longer preparation times are not necessarily related with higher ratings.

### Grouped Summary

I grouped recipes by the preparation time categories and calculated the number of recipes, mean rating, and median rating in each group.

| Preparation time | Number of recipes | Mean rating | Median rating |
|---|---:|---:|---:|
| 30 minutes or less | 36,418 | 4.64 | 5.0 |
| More than 30 minutes | 44,754 | 4.61 | 5.0 |

Quicker recipes have an average rating approximately 0.03 stars higher than the longer recipes. This difference is small, and both groups have received high ratings overall. The comparison motivates a hypothesis test to assess whether the observed difference could reasonably arise by chance.

---

## Assessment of Missingness

### Possible NMAR Missingness

The average_rating column is missing for several recipes, these recipes do not have any available nonzero ratings. Average ratings could be NMAR, meaning that missingness could depend on the unavailable ratings themselves. For example, user satisfaction with a recipe might influence whether they leave a rating. Users who feel indifferent or dissatisfied could choose not to rate it, hence making the available ratings an incomplete representation. This is a possible explanation for the missingness, rather than a conclusion established by the dataset. Additional information such as feedback from people who did not submit ratings, could help explain missingness through observed variables.

### Missingness Dependency Tests

I investigated whether missingness in average_rating is associated with two other variables: the number of recipe steps and the recipe’s submission weekday.

For both the tests, I used 1,000 permutations, a random seed - 80, and a significance level of 0.05. I shuffled values within recipes with missing and available average ratings while preserving the sizes of the two groups.

### Number of Recipe Steps

Null hypothesis: Missingness in average_rating is independent of the number of recipe steps.
Alternative hypothesis: Missingness in average_rating depends on the number of recipe steps.

I used the absolute difference of mean step counts as the test statistic. This would measure whether recipes with missing ratings tend to have more or fewer steps than recipes with available ratings. The observed absolute difference was approximately 1.493, and the permutation test produced a p-value of approximately 0.0010. Since this is below 0.05, I reject the null hypothesis. There is evidence that rating missingness is associated with the number of recipe steps and the recipes without available average ratings tend to have more steps.

<iframe src="missingness.html" title="Recipe step counts by average rating availability" width="590" height="520" frameborder="0" ></iframe>

### Recipe Submission Weekday

Null hypothesis: Missingness in average_rating is independent of the weekday on which the recipe was submitted.
Alternative hypothesis: Missingness in average_rating depends on the recipe’s submission weekday.

I took submission weekday from the submitted column. This shows when the recipe was posted, rather than when a user reviewed it. Since weekdays are categorical, I used total variation distance to compare the distributions of submission weekdays in recipes with missing and available ratings. A larger TVD indicates a greater difference between the distributions. The observed TVD was approximately 0.0224, and the permutation test produced a p-value of approximately 0.2587. Since this is above 0.05, I fail to reject the null hypothesis. This test does not confirm that rating missingness depends on submission weekday.

---

## Hypothesis Testing

I tested whether recipes taking more than 30 minutes receive different mean average ratings from recipes taking 30 minutes or less. I included only recipes with positive preparation times and available average ratings.

### Hypotheses

Null hypothesis: Recipes taking more than 30 minutes and recipes taking 30 minutes or less have the same mean average rating.
Alternative hypothesis: The two groups have different mean average ratings.

### Test Statistic and Method

I used the absolute difference between the two group means as the test statistic. This helps measure the size of the difference in ratings and allows the test to detect a difference in either direction. I chose a significance level of 0.05 and performed a two sided permutation test with 10,000 permutations, using a random seed - 80. For each permutation, I randomly shuffled ratings in the two groups while preserving their original sizes. I then calculated the absolute difference in mean ratings. This produced a distribution of the differences under the null hypothesis.

### Results and Conclusion

Recipes taking 30 minutes or less had a mean average rating of approximately 4.64, compared with 4.61 for recipes taking more than 30 minutes. The observed absolute difference was 0.03. None of the 10,000 permuted differences was at least as large as the observed difference. After using the correction the p-value was approximately 0.000100.

Since the p-value is below 0.05, I reject the null hypothesis. There is evidence that mean ratings differ between the groups, with quicker recipes receiving slightly higher ratings. However, the difference is only about 0.035 stars, so its practical size is small. This result does not establish that reducing preparation time would improve a recipe’s rating.

---

## Framing a Prediction Problem

### Prediction Target

My goal is to predict a recipe’s average user rating, using information available when the recipe is published. This is a regression problem because average ratings are numerical and can include fractional values. The target is the mean of each recipe’s available nonzero ratings. This builds on my earlier analysis by questioning whether preparation time and other recipe details can be used as a source for predicting individual recipe ratings.

### Information Available

The reported preparation time in minutes, ingredient count, and step count are available when a recipe is published. These can therefore be used for predictions. I exclude the other information collected after publication from the predictors. I include recipes with positive preparation times and observed average ratings. Recipes with missing target values are excluded rather than being assigned artificial ratings, leaving the rest of the recipes for modeling.

### Evaluation Metric and Data Split

My primary evaluation metric is root mean squared error (RMSE). It measures prediction error in ratings and gives greater weight to large errors than mean absolute error (MAE). This is useful because substantially overestimating a poorly rated recipe would be a prediction mistake. I also report MAE as a secondary metric.

I use an 80% training and 20% test split, with a random seed - 80. The baseline and final models use the same split so their test performance can be compared fairly. I choose the final model’s settings through cross-validation using only the training data. Since recipes without ratings are excluded, the results may not apply equally well to unrated recipes. Similarly, ratings based on only a few reviews may also be less accurate.

---

## Baseline Model

### Model and Features

My baseline is a linear regression model which predicts the average_rating using preparation time and number of ingredients. Since, Both features are quantitative and there are no ordinal or nominal features, hence no categorical encoding is needed. I used a scikit-learn Pipeline with a ColumnTransformer to select the columns and a LinearRegression model to make the predictions. I trained the model on the training set and checked its performance on the test set which I set in the split.

### Results

I checked whether the model performed better than simply predicting the training set mean rating for every recipe.

| Model | Test RMSE | Test MAE |
|---|---:|---:|
| Training-mean predictor | 0.64 | 0.47 |
| Baseline linear regression | 0.64 | 0.47 |

The baseline’s test RMSE was approximately 0.6421, and its test MAE was about 0.4677. It performed almost the same as always predicting the mean rating. I therefore consider it a weak baseline model. Hence the preparation time and number of ingredients did not help this linear model make better predictions.

For the final model, I will add features and try a random forest to capture more complicated relationships.

---

## Final Model

### Model and Features

My final model is a random forest regressor and it combines predictions from many decision trees and can find more complicated patterns than linear regression. It uses the number of ingredients and steps, along with three new features:

| New feature | Calculation | Why I included it |
|---|---|---|
| Log preparation time | log(1 + minutes) | Expresses preparation times on a smaller scale and can show difference in a tree model. |
| Steps per ingredient | n_steps / n_ingredients | Shows how many instructions there are compared with the number of ingredients to explain complexity. |
| Minutes per step | minutes / n_steps | Larger values could show longer preparation and waiting periods. |

All five features are quantitative and will be available when a recipe is posted. Since there are only quantitative values, no categorical encoding is needed. I used a single scikit-learn Pipeline to create the features and train the model.

### Choosing the Settings

I tested different values for maximum depth which limits the size and complexity of each tree and minimum samples per leaf which stops the model from making predictions based on very small groups of recipes. I used GridSearchCV to compare the settings through three fold cross validation. For each combination, it trained on two parts of the training data and checked predictions on the remaining part, rotating through all three parts. I selected the combination with the lowest average validation RMSE.

| Setting | Values tested | Selected value |
|---|---|---:|
| max_depth | 5, 10, 15 | 5 |
| min_samples_leaf | 10, 30 | 30 |

The forest used 100 trees and a random seed - 80. Its best average validation RMSE was approximately 0.6397. The selected model was then trained on the full training set and evaluated on the same test set as the baseline.

### Results

| Model | Test RMSE | Test MAE |
|---|---:|---:|
| Baseline linear regression | 0.6421 | 0.4677 |
| Final random forest | 0.6414 | 0.4657 |

The final model had slightly lower errors than the baseline. However, RMSE decreased by only about 0.0007, hence the improvement was really small.But we can notice that the new features and random forest helped a little, still these recipe details provide limited information for predicting average ratings.

---

## Fairness Analysis

### Groups and Evaluation Metric

I checked whether the final model predicts ratings equally well for recipes taking 30 minutes or less or the recipes taking more than 30 minutes. I used only the recipes in the test set and my evaluation metric was RMSE.

### Hypotheses

Null hypothesis: The model performs equally well for both groups. Any observed difference in RMSE is due to random chance.
Alternative hypothesis: The model’s RMSE differs between the two groups.

### Test Statistic and Method

I used the absolute difference between the two group RMSE values as the test statistic. I chose a significance level of 0.05 and performed 10,000 permutations, using a random seed - 80. I kept the final model and its predictions fixed and for each permutation, I shuffled the squared prediction errors in the groups while keeping their sizes the same, and then I calculated the absolute difference in RMSE.

### Results and Conclusion

| Preparation-time group | RMSE |
|---|---:|
| 30 minutes or less | 0.62 |
| More than 30 minutes | 0.66 |

The observed absolute difference in RMSE was approximately 0.0458, and the p-value was approximately 0.0054. Since the p-value is below 0.05, I reject the null hypothesis. There is evidence that the model performs differently across the groups, with larger errors for recipes which take more than 30 minutes.

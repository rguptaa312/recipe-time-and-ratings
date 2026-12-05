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

<iframe src = "Avg-recipe-rating.html" title = "Distribution of Average Recipe Ratings" width = "100%" height = "520" frameborder="0" ></iframe>

Average ratings are concentrated near five stars, with a mean of approximately 4.625 and a median of 5. This shows that high ratings are common in the dataset and provides context for evaluating how well a model predicts ratings.

### Bivariate Analysis

To investigate the relationship between preparation time and ratings, I divided recipes into two groups: recipes taking 30 minutes or less and recipes taking more than 30 minutes.

<iframe src="ratings-by-time.html" title="Average ratings by preparation time" width="100%" height="520" frameborder="0" ></iframe>

Both groups have a median rating of 5 stars, and their rating distributions overlap substantially. Recipes taking 30 minutes or less have a slightly higher mean rating, suggesting that longer preparation times are not necessarily associated with higher ratings.

### Grouped Summary

I grouped recipes by the preparation time categories and calculated the number of recipes, mean rating, and median rating in each group.

| Preparation time | Number of recipes | Mean rating | Median rating |
|---|---:|---:|---:|
| 30 minutes or less | 36,418 | 4.64 | 5.0 |
| More than 30 minutes | 44,754 | 4.61 | 5.0 |

Quicker recipes have an average rating approximately 0.03 stars higher than the longer recipes. This difference is small, and both groups have received high ratings overall. The comparison motivates a hypothesis test to assess whether the observed difference could reasonably arise by chance.

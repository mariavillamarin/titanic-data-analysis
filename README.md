# Exploratory Analysis of the Titanic Dataset

This project presents an exploratory data analysis of the **Titanic** dataset using R and RStudio. The objective is to load the dataset, transform categorical variables into factors, create exploratory visualizations, and generate statistical summaries by group.

## Objective

The main objective of this activity is to analyze information about Titanic passengers, observing relationships between variables such as age, fare, sex, passenger class, port of embarkation, and survival.

This analysis aims to answer questions such as:

* How is passenger age distributed?
* Is there a relationship between fare and passenger class?
* Does survival vary according to sex?
* Does survival vary according to passenger class?
* Do the mean and median ages differ across sex and class groups?

## Dataset

The dataset used in this project is `titanic_train`, available in the R package `titanic`.

The dataset contains information about Titanic passengers, including the following variables:

* `PassengerId`: passenger identifier;
* `Survived`: indicates whether the passenger survived;
* `Pclass`: passenger class;
* `Name`: passenger name;
* `Sex`: passenger sex;
* `Age`: passenger age;
* `SibSp`: number of siblings or spouses aboard;
* `Parch`: number of parents or children aboard;
* `Ticket`: ticket number;
* `Fare`: fare paid;
* `Cabin`: cabin number;
* `Embarked`: port of embarkation.

## Packages Used

The following R packages were used:

```r
library(titanic)
library(ggplot2)
library(dplyr)
```

The `titanic` package was used to load the dataset.
The `ggplot2` package was used to create visualizations.
The `dplyr` package was used to manipulate and group the data.

## Analysis Steps

The analysis was developed in an R Markdown file (`.Rmd`) and organized into the following steps:

1. Loading the required libraries;
2. Loading the Titanic dataset;
3. Initial data inspection using `head()`, `dim()`, `str()`, and `summary()`;
4. Transforming categorical variables into factors;
5. Creating an ordered factor for the `Pclass` variable;
6. Creating a scatter plot of age versus fare;
7. Creating a scatter plot of age versus fare colored by passenger class;
8. Applying faceting by sex and port of embarkation;
9. Creating a boxplot of age grouped by sex;
10. Creating a bar plot of survival by passenger class;
11. Analyzing survival according to sex;
12. Analyzing survival according to passenger class;
13. Creating a histogram of age;
14. Grouping the data with `dplyr` by sex and passenger class, calculating mean, count, and median.

## Variable Transformation

Categorical variables were transformed into factors using `lapply`, as required in the activity. The `Pclass` variable was treated as an ordered factor because it represents a hierarchy between first, second, and third class.

Example:

```r
vars_factor <- c("Survived", "Sex", "Embarked")

df[vars_factor] <- lapply(df[vars_factor], factor)

df$Pclass <- ordered(
  df$Pclass,
  levels = c(1, 2, 3),
  labels = c("First", "Second", "Third")
)
```

## Main Visual Analyses

Several visualizations were created to explore the dataset:

* Scatter plot of age versus fare;
* Scatter plot of age versus fare colored by passenger class;
* Scatter plot with faceting by sex and port of embarkation;
* Boxplot of age by sex;
* Bar plot of survival by passenger class;
* Bar plot of survival by sex;
* Histogram of age.

These visualizations helped identify important patterns, such as the concentration of lower fares, higher fares among first-class passengers, and differences in survival between men and women.

## Grouping with dplyr

The data was grouped by `Sex` and `Pclass` in order to calculate statistical measures of age within each group.

```r
summary_sex_pclass <- df %>%
  group_by(Sex, Pclass) %>%
  summarise(
    mean_age = mean(Age, na.rm = TRUE),
    total_count = n(),
    valid_age_count = sum(!is.na(Age)),
    median_age = median(Age, na.rm = TRUE),
    .groups = "drop"
  )
```

This grouping made it possible to compare the mean and median ages of men and women across different passenger classes.

## Conclusions

The analysis shows that survival on the Titanic was related to variables such as sex and passenger class. Women had a higher survival rate than men. In addition, first-class passengers had a higher proportion of survivors compared with third-class passengers.

The age distribution showed a higher concentration of young adult passengers, especially between 20 and 40 years old. However, the `Age` variable contains missing values, which partially limits some conclusions.

The grouped analysis with `dplyr` showed differences between the groups formed by sex and passenger class. However, not all categories have the same number of observations, and some groups have fewer valid age values. Therefore, conclusions should be interpreted carefully, especially for groups with smaller sample sizes.

## How to Run the Project

To run the analysis:

1. Open the `.Rmd` file in RStudio;
2. Install the required packages if they are not already installed;
3. Run the code chunks individually or click **Knit**;
4. RStudio will generate an HTML report with the code, plots, and interpretations.

## Author

Activity developed as part of a data analysis study using R and the Titanic dataset.

* Preliminaty step in data analysis to:
    * Summarize main characteristics of the data
    * Gain better understanding of the data set
    * Uncover relationships between variables
    * Extract important variables
* Question:
**"What are the characteristics that have the most impact on the car price?"**

* Contents
    * Descriptive Statistics
    * GroupBy
    * ANOVA
    * Correlation
    * Correlation - Statistics
# Descriptive Statistics
* Describe basic features of data
* Giving short summaries about the sample and measures of the data
## describe()
This function will give you a clear idea of the distribution of your different variables.  It shows the mean, the total number of data points, the standard deviation, the quantiles and the extreme values. Any NAN values are automatically skipped in these statistics.
```python
df.describe()
```
## Value_Counts()
These are variables that can be divided up into different categories or groups and have discrete values. 
```python
drive_wheels_counts=df["drive-wheels"].values_counts()
drive_wheels_counts.rename(columns={'drive-wheels':'value_counts'}, inplace=True)
drive_wheels_counts.index.name='drive-sheels'
```

| |value_counts|
|drive-wheels| |
|fwd|118|
|rwd|75|
|4wd|8|

## Box Plots
Box plots are great way to visualize numeric data, since you can visualize the various distributions of the data. 
![Box Plots](https://github.com/haianhgcs/Python/blob/master/Wiki/images/boxPlots.PNG "Box Plots")
## Scatter Plots
Scatter plots show the relationship between two variables:
1. Predictor/independent variables on x-axis
2. Target/dependent variable on y-axis

```python
y=df["engine-size"]
x=df["price"]
plt.scatter(x,y)

plt.title("Scatterplot of Engine Size vs Price")
plt.xlable("Engine Size")
plt.ylable("Price")
```
![Scatter Plots](https://github.com/haianhgcs/Python/blob/master/Wiki/images/scatterPlots.PNG "Scatter Plots")
From the scatter plot, we see that as the engine size goes up the price of the car also goes up. This is giving us an initial indication that there is a positive linear relationship between these two variables. 
# GroupBy data
Assume you want to know, is there any relationship between the different types of drive system, forward, rear, and four-wheel drive, and the price of the vehicles? If so, which type of drive system adds the most value to a vehicle? It would be nice if we could group all the data by the different types of drive wheels and compare the results of these different drive wheels against each other.
Use Panda dataframe.Groupby() method:
* Can be applied on categorical variables
* Group data into categories
* Single or multiple variables

```python
df_test = df[''drive-wheels', 'body-style', 'price']
df_grp = df_test.groupby(['drive-wheels','body-style'], as_index=False).mean()
df_grp
```
## Pivot()
* One variable displayed along the columns and the other variable displayed along the rows
df_pivot = df_grp.pivot(index='drive-wheels', column='body-style')
![Pivot](https://github.com/haianhgcs/Python/blob/master/Wiki/images/pivot.PNG "Pivot")
## Heat map
Plot target variable over multiple variables
```python
plt.pcolor(df_pivot, cmap="RdBBu')
plt.colorbar()
plt.show()
```
![Heat map](https://github.com/haianhgcs/Python/blob/master/Wiki/images/heatMap.PNG "Heat map")

# Analysis of Variance (ANOVA)
* Statistical comparison of groups
* Example: average price of difference verhicle makes
Assume that we want to analyze a categorical variable and see the correlation among different categories. For example, consider the car data set. The question we may ask is **how different categories of the make feature**, as a categorical variable, **has impact on the price**?  The diagram shows the average price of different vehicle makes. 
![Heat map](https://github.com/haianhgcs/Python/blob/master/Wiki/images/avgDiagram.PNG "Heat map")
We do see a trend of increasing princes as we move right along the graph. But which category in the make feature has the most, and which one has the least impact on the car price prediction?
As we can see from the bar chart, we expect a small F-score between Hondas and Subaru because there is a small difference between the average prices. On the other hand, we can expect a large F-value between Hondas and Jaguars. Because the differences between the prices is very significant. However from this chart, we do not know the exact variances. So let's perform an ANOVA test to see if our intuition is correct. 
## ANOVA
* **AN**alysis **O**f **VA**riance (ANOVA)
* Why do we perform ANOVA?
    * Finding correlation between different groups of a categorical variable
        *  According to the car data set, we can use ANOVA to see if **there is any difference in mean price for the different car make, such as Subaru and Honda**
* What we obtain from ANOVA? The ANOVA test returns two values:
    * **F-test score**: variation between sample group means divided by variation within sample group (or the ratio of variation between the group's mean over the variation within each of the sample groups.)
    * **p-value**: confidence degree

## ANOVA - F-test
* Small F imply poor correlation between variable categories and target variable
![F-test](https://github.com/haianhgcs/Python/blob/master/Wiki/images/ftest.PNG "F-test")
Because as we can see, the variation of the prices in each group of data is way larger than the differences between the average values of each group.
Looking at this diagram, assume that Group 1 is Honda and Group 2 is Subaru. Both are the make feature categories. Since the F-score is small, the correlation between price as the target variable and the groupings is weak. 

* Large F imply strong correlation between variable categories and target variable
![F-test](https://github.com/haianhgcs/Python/blob/master/Wiki/images/ftestL.PNG "F-test")
The variation between the averages of the two groups is comparable to the variations within the two groups. 
Assume that Group 1 is Jaguar and Group 2 is Honda. Both are the make feature categories. Since the F-score is large, that's the correlation is strong in this case. 

ANOVA between "Honda" and "Subaru"
```python
df_anova=df[["make","price"]]
grouped_anova=df_anova.groupb([["make"]])
anova_results_1=starts.f_oneway(grouped_anova.get_group("honda")["price"], grouped_anova.get_group("subaru")["price"])
```
ANOVA results: F=0.19744031275, p=F_onewayresult(statistic=0.1974430127), pvalue=0.660947824)

```python
anova_results_1=starts.f_oneway(grouped_anova.get_group("honda")["price"], grouped_anova.get_group("jaguar")["price"])
```
ANOVA results: F=0.19744031275, p=F_onewayresult(statistic=400.92589), pvalue=1.05861)

**All in all, we can say that there is a strong correlation between a categorical variable and other variables, if the ANOVA test gives us a large F-test value and a small p-value.**

# Correlation
## What is Correlation?
Correlation is a statistical metric for measuring to what extent different variables are interdependent. In other words, when we look at two variables over time, if one variable changes how does this affect change in the other variable?

* Measures to what extent different variables are interdependent
* For example:
    * Lung cancer -> Smoking
        * Smoking is known to be correlated to lung cancer. Since you have a higher chance of getting lung cancer if you smoke
    * Rain -> Umbrella
        * There is a correlation between **umbrella** and **rain** variables where more precipitation means more people use umbrellas. Also, if it doesn't **rain** people would not carry **umbrellas**. 

* Correlation doesn't imply causation
    *  In fact, we can say that umbrella and rain are correlated but we would not have enough information to say whether the umbrella caused the rain or the rain caused the umbrella.

## Correlation - Positive Linear Relationship
Let's look at the correlation between engine size and price.
This time we'll visualize these two variables using a scatter plot and an added linear line called a **regression line**, which indicates the relationship between the two. The main goal of this plot is to see whether the **engine size** has any impact on the **price**.
```python
sns.regplot(x="engin-size", y="prices", data=df)
Plt.ylim(0,)
```
![Correlation between engine-size and price](https://github.com/haianhgcs/Python/blob/master/Wiki/images/correlation.png "Correlation between engine-size and price")
In this example, you can see that the straight line through the data points is very steep which shows that there's a positive linear relationship between the two variables. With increase in values of engine size, values of price go up as well and the slope of the line is positive. So there is a positive correlation between engine size and price.

## Correlation - Negative Linear Relationship
Let's look at the relationship between **highway miles** per gallon to see its impact on the car **price**
```python
sns.regplot(x="highway-mpg", y="prices", data=df)
plt.ylim(0,)
```
![Correlation between highway-mpg and price](https://github.com/haianhgcs/Python/blob/master/Wiki/images/correlation.png "Correlation between engine-size and price")
As we can see in this plot, when highway miles per gallon value goes up the value price goes down. Therefore there is a negative linear relationship between highway miles per gallon and price. Although this relationship is negative the slope of the line is steep which means that the highway miles per gallon is still a good predictor of price. These two variables are said to have a negative correlation. 

## Correlation - Week correlation
```python
sns.regplot(x="peak-rmp", y="prices", data=df)
plt.ylim(0,)
```
![Correlation between peak-rmp and price](https://github.com/haianhgcs/Python/blob/master/Wiki/images/correlationWeak.PNG "Correlation between engine-size and price")
Both low peak RPM and high values of peak RPM have low and high prices. Therefore, we cannot use RPM to predict the values. 
# Pearson Correlation
* Measure the strength of the correlation between two features
    * Correlation coefficient
    * P-value
* Correlation coefficient
    * Close to +1: large Positive relationship
    * Close to -1: large Negative relationship
    * Close to 0: No relationship
* P-value
    * P-value < 0.001 Strong certainty in the result
    * P-value < 0.05  Moderate certainty in the result
    * P-value < 0.1   Weak certainty in the result
    * P-value > 0.1   No certainty in the result
* Strong Correlation
   * Correlation coefficient close to 1 or -1
    * P value less than 0.001

## Pearson Correlation - Example
```
Pearson_coef,p_value=stats.personr[['horsepower'],df['price']]
```
* **Pearson correlation**: 0.81
* **P-value**: 9.35e-48
We can see that the correlation coefficient is approximately.8, and this is close to 1. So there is a strong positive correlation. We can also see that the P-value is very small, much smaller than.001. And so we can conclude that we are certain about the strong positive correlation.

Taking all variables into account, we can now create a heatmap that indicates the correlation between each of the variables with one another. 

![Heat map](https://github.com/haianhgcs/Python/blob/master/Wiki/images/heatMapForPersonrCorrelation.png "Correlation between all variable and price")

The color scheme indicates the Pearson correlation coefficient, indicating the strength of the correlation between two variables. We can see a diagonal line with a dark red color, indicating that all the values on this diagonal are highly correlated. This makes sense because when you look closer, the values on the diagonal are the correlation of all variables with themselves, which will be always 1. This correlation heatmap gives us a good overview of how the different variables are related to one another and, most importantly, how these variables are related to price. 

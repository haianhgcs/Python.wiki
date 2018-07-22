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

```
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
```
plt.pcolor(df_pivot, cmap="RdBBu')
plt.colorbar()
plt.show()
```
![Heat map](https://github.com/haianhgcs/Python/blob/master/Wiki/images/heatMap.PNG "Heat map")

# Analysis of Variance (ANOVA)
* Statistical comparison of groups
* Example: average price of difference verhicle makes

## ANOVA
* ANalysis Of Variance (ANOVA)
* Why do we perform ANOVA?
    * Finding correlation between different groups of a categorical variable
* What we obtain from ANOVA?
    * F-test score: variation between sample group means divided by variation within sample group
    * p-value: confidence degree

## ANOVA - F-test
Small F imply poor correlation between variable categories and target variable
![F-test](https://github.com/haianhgcs/Python/blob/master/Wiki/images/ftest.PNG "F-test")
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
![Box Plots](https://github.com/haianhgcs/Python/blob/master/Wiki/images/scatterPlots.PNG "Box Plots")
From the scatter plot, we see that as the engine size goes up the price of the car also goes up. This is giving us an initial indication that there is a positive linear relationship between these two variables. 
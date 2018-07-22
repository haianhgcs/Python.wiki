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
```
df.describe()
```
## Value_Counts()
These are variables that can be divided up into different categories or groups and have discrete values. 
```
drive_wheels_counts=df["drive-wheels"].values_counts()
drive_wheels_counts.rename(columns={'drive-wheels':'value_counts'}, inplace=True)
drive_wheels_counts.index.name='drive-sheels'
```
||value_counts|
|drive-wheels||
|fwd|118|
|rwd|75|
|4wd|8|
## Box Plots
Box plots are great way to visualize numeric data, since you can visualize the various distributions of the data. 
![Box Plots](https://github.com/haianhgcs/Python/blob/master/Wiki/images/boxPlots.PNG "Box Plots")

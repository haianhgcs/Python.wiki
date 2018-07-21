If you're unfamiliar with the term, data pre-processing is a necessary step in data analysis. It is the process of converting, or mapping data from one raw form into another format, to make it ready for further analysis. Data pre-processing is often called **data cleaning** or **data wrangling**, and there are likely other terms.

1. Identify and handle missing values. 
    * A missing value condition occurs whenever a data entry is left empty. 
2. Data formats. 
    * Data from different sources maybe in various formats, and different units or in various conventions. We will introduce some methods in Python pandas that can standardize the values into the same format, or unit, or convention. 
3. Data normalization (centering/scaling). 
    * Different columns of numerical data, may have very different ranges, and direct comparison is often not meaningful. Normalization is a way to bring all data into a similar range for more useful comparison. Specifically, we'll focus on the techniques of centering and scaling. 
4. Data binning. 
    * Binning creates bigger categories from a set of numerical values. It is particularly useful for comparison between groups of data. 
5. Categorical variables
    * Show you how to convert categorical values into numeric variables to make statistical modeling easier. 
In Python, we usually perform operations along columns. Each row of the column represents a sample, i.e a different used car in the database. You access a column by specifying the name of the column. For example, you can access symboling and body style, each of these columns is a pandas series. There are many ways to manipulate data frames in Python. For example, you can add a value to each entry of a column. To add one to each symboling entry, use this command. This changes each value of the data frame column by adding one to the current value. 
# Dealing with Missing Values
## Missing Values
* What is missing value?
* Missing values occur when no data value is stored for a variable (feature) in an observation.
* Could be represented as "?", "N/A", 0 or just a blank cell
## How to deal with missing data?
* **Check with the data collection source**
    * check if the person or group that collected the data can go back and find what the actual value should be
* **Drop the missing values** 
    * drop the variable
    * drop the data entry 
- If you don't have a lot of observations with missing data, usually dropping the particular entry is the best.
* **Replace the missing values** 
        * If you're removing data, you want to look to do something that has the least amount of impact. Replacing data is better since no data is wasted. However, it is less accurate since we need to replace missing data with a guess of what the data should be.
    * replace it with an average (of similar datapoints) 
        *  An example, suppose we have some entries that have missing values for the normalized losses column and the column average for entries with data is 4500.  While there is no way for us to get an accurate guess of what the missing value is under the normalized losses column should have been, you can approximate their values using the average value of the column 4500.
    * replace it by frequency
        *  But what if the values cannot be averaged as with categorical variables? For a variable like fuel type, there isn't an average fuel type since the variable values are not numbers. In this case, one possibility is to try using the mode, the most common like gasoline.
    * replace it based on other functions
        *  This is usually because the data gathered knows something additional about the missing data. For example, he may know that the missing values tend to be old cars and the normalized losses of old cars are significantly higher than the average vehicle
* Leave it as missing data
## Drop missing Values dataframes.dropna()
```python
df.dropna(axis=0) // drops the entire row
df.dropna(axis=1) // drops the entire column
df.dropna(subset=["price"], axis=0, inplace = True) // Allows the modification to be done on the data set directly, means writes the result back into the data frame. Equal to below line of code
df = df.dropna(subset=["Price"], axis=0)
```
## Replace missing Values df.replace(missing_value, new_value)
```python
# Replace missing value by average value
mean = df["normalized-looses"].mean()
df["normalized-losses"].replace(np.nan, mean)
```
# Data Formatting
* Data are usually collected from different places and stored in different formats
* Bringing data into a common standart of expression allows users to make meaningful comparion
    * Non-formatted:
        * confusing
        * hard to aggregate
        * hard to compare
    * Formatted
        * more clear
        * easy to aggregate
        * easy to compare
* For example, people may use different expressions to represent New York City, such as **New york**, **NY**, **N.Y.**, and **New York**. Sometimes, this unclean data is a good thing to see. For example, if you're looking at the different ways people tend to write New York, then this is exactly the data that you want. Or if you're looking for ways to spot fraud, perhaps writing N.Y. is more likely to predict an anomaly than if someone wrote out New York in full. But perhaps more often than not, we just simply want to treat them all as the same entity or format to make statistical analyses easier down the road.
## Applying calculations to an entire column
* Convert "mpg" (city-miles per gallon) to "L/100km" (city-liters per 100 kilometers) in Car dataset
```python
df["city-mpg"] = 235/df["city-mpg"]
df.rename(columns={"city_mpg":"city-L/100km"}, inplace=True)
```
## Incorrect data types
* Sometimes the wrong data type is assigned to a feature
df["price"].tail(5)
* There are mmany data types in pandas
    * Object: "A", "Hello"...
    * Int64: 1,3,5
    * Float64: 2.123,632.31,0.12
## Correcting data types
To identify data types:
    * Use dataframe.dtypes() to identify data type
To convert data types:
    * Use dataframe.astype() to convert data type
Example: convert data type to integer in column "price"
```python
df["price"] = df["price"].astype("int")   // using int for the price column
df["price"] = df["price"].astype("float") // using float for the price column
```
# Data Normalization
* Uniform the features value with different range
**Example 1:**
When we take a look at the used car data set, we notice in the data that the feature length ranges from 150-250, while feature width and height ranges from 50-100. We may want to normalize these variables so that the range of the values is consistent. This normalization can make some statistical analyses easier down the road.

|length|width|height|
|---|---|---|
|168.8|64.1|48.8|
|168.8|64.1|48.8|
|171.2|65.5|52.4|
|176.6|66.4|54.3|
|177.3|66.3|53.1|

By making the ranges consistent between variables, normalization enables a fair comparison between the different features, making sure they have the same impact. It is also important for computational reasons

|scale|[150,250]|[50,100]|[50,100]|
|impact|large|small|small|

**Example 2:**
Consider a data set containing two features, age and income. Where age ranges from 0-100, while income ranges from 0-20,000 and higher. Income is about 1,000 times larger than age and ranges from 20,000-500,000.When we do further analysis, like linear regression for example, the attribute income will intrinsically influence the result more due to its larger value. But this doesn't necessarily mean it is more important as a predictor. So, the nature of the data biases the linear regression model to weigh income more heavily than age.

|age|income|
|---|---|
|20|100000|
|30|20000|
|40|500000|

**Not-normaized**
* "age" and "income" are in different range
* hard to compare
* "income" will influence the result more

|age|income|
|---|---|
|0.2|0.2|
|0.3|0.04|
|0.4|1|

**Normaized**
* similar value range
* similar intrinsic influence on analytical model

## Methods of normalizing data
Several approaches for normalization
1. *Simple Feature scaling*
Divides each value by the maximum value for that feature. This makes the new values range between zero and one.
```python
x_new = x_old / x_max
```
```python
df["length] = df["length"]/df["length"].max()
```
2. **Min-Max**
The resulting new values range between zero and one
```python
x_new = (x_old - x_min) / (x_max - x_min)
```
```python
df["length] = (df["length"] - ["length"].min())/(df["length"].max() - ["length"].min())
```
3. **Z-score or standard score**
The resulting values hover around zero, and typically range between negative three and positive three but can be higher or lower
```python
x_new = (x_old - mu)/ sigma
```
* mu: the avarage of the feature
* sigma: the standard deviation 

```python
df["length] = (df["length"] - ["length"].mean())/df["length"].std()
```

# Binning
* Binning: Grouping of values into "bins". For example, you can bin age into 0-5, 6-10, 11-15, and so on
* Converts numeric into categorical variables. Sometimes this binning can improve accuracy of the predictive models
* Group a set of numerical values into a set of "bin". Sometimes to have a better understanding of the data distribution
Example:
"price" is an feature range from 5,000 to 45,000, he wants to have a better representation of price

|price|5000,10000,12000,12000|30000,31000|39000,44000,44500|
|bins:|low|mid|high|
```python
# Specify that we want three bins
# But the function cut requires an extra bin, then we divice by 4
binWidth = int((max(df["price"]) - min(df["price"]))/4 )

# Build the bin array from min value to max value using above bin width
bins = range(min(df["price"]), max(df["price"]), binwidth)

# Create labels for each bin
group_names = ['Low','Medium','High']

# Create a column similar to the one with the group price of a car
df['price_binned'] = pd.cut(df['price'], bins, labels=group_names)

# Then user visualize to visual the distribution of the data after they've been divided into bins
```

# Turning categorical variables into quantitative variables
## Categorical Variables
**Problem:**
* Most statistical models cannot take in the objects/strings as input

|Car|Fuel|...|
|---|---|---|
|A|gas|...|
|B|diesel|...|
|C|gas|...|
|D|gas|...|

## Categorical -> Numeric
**Solution: "One-hot encoding"**
* Add dummy variables for each unique category
* Assign 0 or 1 in each category

|Car|Fuel|...|gas|diesel|
|---|---|---|---|---|
|A|gas|...|1|0|
|B|diesel|...|0|1|
|C|gas|...|1|0|
|D|gas|...|1|0|

Dummy variables in Python pandas
* Use pandas.get_dummies() method
* Convert categorical variables to dummy variables (0 or 1)
```python
pd.get_dummies(df['fuel'])
```
Result

|fuel|
|---|
|gas|
|diesel|
|gas|
|gas|

To

|gas|diesel|
|---|---|
|1|0|
|0|1|
|1|0|
|1|0|

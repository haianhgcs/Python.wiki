# Import Data
## Two importance properties
* Format
** various formats: .csv, .json, .xlsx, .hdf ...
* File Path of dataset
** Computer: /Desktop/mydata.csv
** Internet: https://archive.ics.uci.edu/autos/imports-85.data
## Importing using Panda
```python
import pandas as pd
url = "https://archive.ics.uci.edu/ml/machine-learningdatabases/autos/imports-85.data"
df = pd.read_csv(url)                // Read with header
df = pd.read_csv(url, header = None) // Read without header
```
## Printing the dataframe in python
* **df** prints the entire dataframe (not recommended for large datasets
* **df.head(n)** show the first n rows of data frame
* **df.tail(n)** shows the bottom n rows of data frame
## Adding headers
```
headers = ["symboling","normalized-losses","make","fuel-type","aspiration","num-of-doors","body-style","drive-wheels","engine-location","wheel-base","length","width","height","curb-weight","engine-type","num-of-cylinders","engine-size","fuel-system","bore","stroke","compression-ratio","horsepower","peak-rpm","city-mpg","highway-mpg","price"]

df.columns=header
```
# Exporting a Pandas dataframe to CSV
* presreve progress anytime by saving modified dataset using
```
path="C:\Windows\...\automobile.csv"
df.to_csv(path)
```
# Importing/Exporting to different formats in Python
|Data Format | Read | Save|
|---|---|---|
|csv|pd.read_csv()|df.to_csv()|
|json|pd.read_json()|df.to_json()|
|Excel|pd.read_excel()|df.to_hdf()|
|s1l|pd.read_sql()|df.to_sql()|
# Basic insights from the data
* Understand your data before you begin any analysis
* Should check:
    * Data Types
    * Data Distribution
* Locate potential issues with the data
# Basic Insights of Dataset - Data Types
|Pandas Type|Native Python Type|Description|
|---|---|---|
|object|string|numbers and strings|
|int64|int|Numeric characters|
|float64|float|Numeric characters with decimals|
|datetime64, timedelta[ns]|N/A (but see datetime module in Python's standard library)|time data|
# Why check data types? 
There are two reasons to check data types in a data set:
* **potential info and type mismatch**. 
    * Pandas automatically assigns types based on the encoding it to text from the original data table. For a number of reasons, this assignment may be incorrect. For example, it should be awkward if the car price column, which we should expect to contain continuous numeric numbers, is assigned the data type of object. It would be more natural for it to have the float type. Jerry may need to manually change the date type to float. 
* **compatibility with python methods**
    * The second reason is that allows an experienced data scientist to see which Python functions can be applied to a specific column. For example, some math functions can only be applied to numerical data. If these functions are applied to non-numerical data, an error may result.
 
In pandas, we use dataframe.dtypes to check data types
```
df.dtypes
```
To learn about the distribution of data in each column, we use dataframe.describe()
```
df.describe()              // Return a statistical summary
df.describe(include="all") // provides full summary statistics
```
Get a concise summary of your DataFrame
```
df.info // show the top 30 rows and bottom 30 rows of the DataFrame
```

#Lab
```
# import pandas library
import pandas as pd

# read the online file by the URL provides above, and assign it to variable "df"
path="https://archive.ics.uci.edu/ml/machine-learning-databases/autos/imports-85.data"
df = pd.read_csv(path,header=None)

# show the first 5 rows 
df.head(5)

# show the bottoms 10 rows 
df.tail(10)

# create headers list
headers = ["symboling","normalized-losses","make","fuel-type","aspiration", "num-of-doors","body-style",
         "drive-wheels","engine-location","wheel-base", "length","width","height","curb-weight","engine-type",
         "num-of-cylinders", "engine-size","fuel-system","bore","stroke","compression-ratio","horsepower",
         "peak-rpm","city-mpg","highway-mpg","price"]
headers

# Replace headers and recheck our data frame:
df.columns = headers
df.head(10)

# Drop missing values along the column "price" as follows:
df.dropna(subset=["price"], axis=0)

# Find the name of the columns of the dataframe:
df.columns

# Save the dataset
df.to_csv("automobile.csv")

# check the data type of data frame "df" by .dtypes
df.dtypes

# get a statistical summary of each column, such as count, column mean value, column standard deviation, etc.
df.describe() // summary of all numeric-typed (int, float) columns 
df.describe(include = "all") // describe all the columns in "df"

# You can select the columns of a data frame by indicating the name of each column. For example, you can select the three columns as follows:
# dataframe[[' column 1 ',column 2', 'column 3'] ]
# Where "column" is the name of the column, you can apply the method ".describe()" to get the statistics of those columns as follows:
# dataframe[[' column 1 ',column 2', 'column 3'] ].describe()
# Apply the method to ".describe()" to the columns 'length' and 'compression-ratio'.
df[['length', 'compression-ratio']].describe()

# look at the info of "df"
df.info
df.info()

```
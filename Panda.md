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
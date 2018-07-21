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
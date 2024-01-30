# Introduction to Pandas
In the days of Big Data, there is more and more need for everyone to have basic data analysis skills. Pandas is a library in Python that makes analyzing and manipulating data much simpler than ever before. Compared to other data analysis tools, such as R and SQL, the Pandas library is far more user-friendly in terms of being able to quickly learn syntax and in its compatibility with different data types. Pandas’s vast variety of functionality allows it to support all kinds of users from engineers in industry to students. My personal introduction to Pandas came when I was working in a company and doing analysis on their device usage data. Here I primarily used the counting and average functionalities. Since then, I have used the data visualization functions for my courses at UCLA. Pandas’s versatility and compatibility with Python makes it one of the most robust and easy to use data analysis tools, and a must have for anyone interested in the field. In this article, we will explore the process of setting up with Pandas along with common applications and functions.
## History of Pandas
Pandas was created by Wes McKinney in 2008. Wes also helped to create Apache Arrow. The basis for Pandas is matplotlib for data visualization and numpy for the advanced math calculations. Before the creation of Pandas, basic Python was used for data analysis, which could be tiresome and out-of-reach for newer developers. This entailed writing code to split csv files on commas and newlines, and then analyzing said data using loops. Not only was this far more inefficient, it also had little handling for error cases in case a file was poorly formatted. The Pandas library is continually being updated, with new features being added as technology develops. For instance, with new versions of Pandas, users can specify what engine to use when reading in a .csv file into a dataframe. This is helpful to optimize for efficiency and multithreading.
## Why use Pandas?
Pandas is one of the most popular Python packages for data manipulation and analysis, and there are many reasons for its popularity. First of all, Pandas is relatively simple to use, and the large amount of documentation and tutorials on the web mean that new users can get started relatively quickly. Additionally, it offers a large suite of tools, meaning it is widely applicable and flexible depending on the situation, and requires less hardcoding of functions by the user. Lastly, Pandas is robust, meaning it is designed for real-life datasets that may have errors or missing values, or need to be reformatted. Because it was designed with this in mind, it is much simpler to fix these and doesn’t raise errors.

However, there are definitely alternatives to Pandas. One of the most popular is NumPy, which is a python package that adds support for larger multi-dimensional arrays, and provides a suite of high-level data operators. Rather than using series and dataframes, NumPy organizes data in multi-dimensional arrays. NumPy is best suited to numerical data, while Pandas is better for tabular data. Additionally, Pandas works better on larger datasets with more rows, and NumPy has better performance for smaller datasets. Because of that, indexing of Pandas series is much slower compared to NumPy. Lastly, Pandas consumes more memory than NumPy, which is memory efficient. Because of these key differences, it is important before choosing a package to first evaluate the data and see which module is better suited for your purposes.
## Setting Up with Pandas
### To install Pandas:
Run `pip install pandas` in your command line, assuming Python and pip are already installed.
## Pandas Data Structures
The two key data structures in Pandas are the series and the dataframe. The series is effectively a column in a table, so a one-dimensional array. Whereas the dataframe is a representation of a table itself, so a two-dimensional array. Series are used much less frequently than dataframes, since our need to process data is mostly applicable to tables and not lists. However, if one simply wanted to perform analysis on a list of data, for instance, getting information about a grade distribution, that is something Pandas can handle very easily. 
### Creating a Pandas Dataframe
Most of our analysis operation will be performed on a Pandas dataframe. We can create this in many ways, but the most common are either from a Python dictionary or from a spreadsheet.  
For dictionary:
```python
import pandas as pd
dict = {'name': ['Krisha', 'Isabella', 'Jolin', 'Maya'], 'favorite food':['Brownies', 'Cookies', 'Pie', 'Muffins']}
df = pd.dataframe(dict)
```
For spreadsheet (data.csv): 
```python
import pandas as pd
df = pd.read_csv('data.csv')
```
A Pandas dataframe is basically just a table or spreadsheet that is compatible with Pandas. One important thing to note is that we can isolate specific columns when we load in a dataframe. For example, when I was working with Pandas at a company, we had a very large dataset and loading in each column was both time consuming and unnecessary. This functionality of Pandas when creating the dataframe allows one to isolate only the relevant columns. For example, we can do this:
```python
import pandas as pd
df = pd.read_csv('data.csv', usecols = [0,1])
```
It's important to note that usecols can accept a list of both indexes or column labels.
## Key Functionality in Pandas
### Data Visualization in Pandas
To visualize data in Pandas, we can use the plot() function with a dataframe or series along with the matplotlib.pyplot. With this function we can also specify the kind of plot (line, bar, histogram, scatter, etc.) and the titles of both the axes and the plot itself. For example:  
```python
import pandas as pd
import matplotlib.pyplot as plt
df = pd.read_csv('data.csv')
df.plot(kind = ‘scatter’, x = ‘Time’, y = ‘Count’)
plt.show()
```
This produces an output like this:
<img width="395" alt="Screen Shot 2023-11-07 at 6 44 28 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/29986734/91a95a9c-ef71-4cb9-bca1-a784fd7417c7">
### Date and Time in Pandas
Generally, when doing data analysis, having a date and time can be helpful. In order to convert a dataframe containing times, we can use the ‘pd.to_datetime()’ function, which will convert the row into type of datetime64. We can subtract datetime64 values in order to get duration as well. The date and time functionality is most useful when plotting any interval-based data. For instance, if someone is keeping track of their heart rate at irregular intervals in a spreadsheet with columns for time and HR, we could plot it like this: 
```python
import pandas as pd
Import matplotlib.pyplot as plt
df = pd.read_csv('data.csv')
dates = pd.to_datetime(df[dates])
plt.plot(dates, df[HR])
plt.show() 
```
As you can see, we can use the to_datetime() function to make sure it is a standardized set of timestamps.
### Pivot Tables in Pandas
Pivot tables are a key part of data analysis, especially in SQL. They allow us to quickly summarize large amounts of data, making it easy to identify specific patterns or trends. Basically the function will take in a dataframe, along with some parameters, and output a summarized view of the data. The parameters for the function are as follows:  
Data: The dataframe
Values: Column or columns to aggregate
Index: Keys to group by on the pivot table index
Aggfunc: An aggregate function specified to make the pivot table  
For example, creating a pivot table based on data of a table containing classes and grades:  
```python
import pandas as pd
df = pd.read_csv('data.csv')
Pv = pd.pivot_table(df, index = [‘class]’, columns = [‘grade’], aggfunc = “mean”)
```
This would create a pivot table outlining the average grade for each class, without having to iterate through the table and manually calculate that. It is important to note that we could change the aggfunc to find the mode or max of each class as well. As you can see, the pivot table in particular makes data analysis dramatically simpler, as before we would have had to write many more lines of code to achieve the same result. 
### Concatenating and joining data
One key operation that may need to be performed either after or before processing is that of combining multiple dataframes into one. This could be due to having separate inputs that need to be combined before further processing, or wanting to combine outputs in order to visualize them.

Concatenating data in Pandas means to merge multiple series or dataframes along a shared index or column. The function to do this is `concat()`, and the arguments to be passed are a list of objects to be concatenated, and the axis along which to concatenate, 0 indicating index and 1 indicating columns. If we think of the dataframes as a spreadsheet, concatenating along the index would mean extending the spreadsheet vertically, and along the columns would mean extending it horizontally. 

```
frames = [df1, df2, df3]
result = pd.concat(frames)
```
The above code, since we default to joining along the index, will result in the following merge logic:

![](https://pandas.pydata.org/docs/_images/merging_concat_basic.png)

We can also join using the `DataFrame.join()` method. This method combines the columns of multiple dataframes into a single object, even if the input dataframes don’t have the same index. It takes as input a series, dataframe, or list of dataframes/series to be joined. For example:
```
result = left.join(right)
```
Here, left and right are two Pandas objects.

### Cleaning up data
Frequently when working with real-world datasets, you will need to sanitize your inputs, meaning to remove or fix missing or duplicate values. Pandas has built-in methods to handle this. 

To detect missing values, we can use the `isna()` or `notna()` methods. These methods take in a Pandas object and either output an array-like object indicating the location of missing values (in the case of `isna()`) or output a boolean indicating the presence of missing values (in the case of `notna()`).

To detect duplicate labels, we can use `Index.is_unique`, which returns a boolean value. This is important because some Pandas operations don’t work with duplicates present. We can also use `Index.duplicated()` to get an boolean array indicating which labels are repeated.

### Function application
Once you have cleaned up your data, you are finally ready to apply functions to the data. You can use built-in Pandas operators, or you can use other libraries or write your own functions. Either way, there are multiple ways to apply functions to your data. This article, being an introduction, will focus on two: tablewise and row- or column-wise.

Tablewise operators refer to functions acting on the entire dataframe or series. For these, we can use the `pipe()` method, to chain multiple methods together. `pipe()` can be used in series, which makes it easier to use multiple methods at a time and pass inputs to those methods. For example, the below code will apply `my_function_1` and then `my_function_2` with the argument 1, to the dataframe `my_df`.

```
my_df.pipe(my_function_1).pipe(my_function_2, func_arg=1)
```

Row- or column-wise operators can be applied using the `apply()` method, as shown below. In this example, we are using the NumPy package and Python's built-in lambda functions to find the mean of each column. There is an optional axis parameter to change this, and axis=1 will apply the formula along rows.

```
my_df.apply(lambda x: np.mean(x))
```

### Multiprocessing with Pandas
To me, one of the best features of Pandas is its compatibility with multiprocessing in Python. By design, when Pandas functionality is run, its done with a single core. This works for more basic data analysis, but when you have larger datasets, it can become very inefficient. That is where multiprocessing can help. In the past, I have used multiprocessing with Pandas, but it was a very manual process. I had to pass different sections of the dataset to different cores and have them compute in parallel. Obviously, this helped make the process far more efficient, but it required much more time and effort on my part. Now, a new python library has been released called Modin. Modin.pandas has all the same functionality as the original pandas, but makes use of all the cores on your device, instead of just one. To install modin, we can do:
 ```
pip install modin
pip install “modin[all]”
```
Now instead of using `import pandas as pd`, we can just use `import modin.pandas as pd`. This functionality has now made it so much easier to make full use of our computation power in a user-friendly way. You can see the difference made even with a simple read_csv() in this chart: <br>
<img width="316" alt="Screenshot 2024-01-08 at 1 41 41 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/29986734/b3e45156-e91f-41f8-b84d-cea0fe5bceab">

## Conclusion
This article outlines the basic functions of Pandas and should give readers an insight into how it may be applied to their data analysis needs. It shows how to manipulate data using pivot tables, how to isolate specific data types (such as date and time), and it specifies how to visualize the data using plots. We also discuss the different applications of pandas based on an analyst’s needs. While the basic functionality is enough for most students, for those in industry looking for efficiency, the ability to isolate specific columns and make use of multiprocessing is enormous. Also, since Pandas is relatively young, more libraries and functionality is being added as need arises. When I was working with Pandas two years ago and used multiprocessing, I did everything manually. Now, there is an entire library that was created to simplify this task. Overall, Pandas is a great tool for data analysts of any skill level and one that is constantly evolving. 

## References
Pandas: https://pandas.pydata.org
Modin: https://modin.readthedocs.io/en/stable/

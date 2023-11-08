# Introduction to Pandas
In this time of Big Data, there is more and more need for everyone to have basic data analysis skills. Pandas is a library in Python that makes analyzing and manipulating data much simpler than ever before. Compared to other data analysis tools, such as R and SQL, the Pandas library is far more user-friendly in terms of being able to quickly learn syntax and in its compatibility with different data types. In this article, we will explore the process of setting up with Pandas along with common applications and functions.
## History of Pandas
Pandas was created by Wes McKinney in 2008. Wes also helped to create Apache Arrow. The basis for Pandas is matplotlib for data visualization and numpy for the advanced math calculations. Before the creation of Pandas, basic Python was used for data analysis, which could be tiresome and out-of-reach for newer developers. The Pandas library is continually being updated, with new features being added as technology develops. For instance, with new versions of Pandas, users can specify what engine to use when reading in a .csv file into a dataframe. This is helpful to optimize for efficiency and multithreading.
## Setting Up with Pandas
### To install Pandas:
Run `pip install pandas` in your command line, assuming Python and pip are already installed.
## Pandas Data Structures
The two key data structures in Pandas are the series and the dataframe. The series is effectively a column in a table, so a one-dimensional array. Whereas the dataframe is a representation of a table itself, so a two-dimensional array. Series are used much less frequently than dataframes, since our need to process data is mostly applicable to tables and not lists.
### Creating a Pandas Dataframe
Most of our analysis operation will be performed on a Pandas dataframe. We can create this in many ways, but the most common are either from a Python dictionary or from a spreadsheet.  
For dictionary:
```python
import pandas as pd
dict = {'name': ['Krisha', 'Isabella', 'Jolin', Maya'], 'favorite food':['Brownies', 'Cookies', 'Pie', 'Muffins']}
df = pd.dataframe(dict)
```
For spreadsheet (data.csv): 
```python
import pandas as pd
df = pd.read_csv('data.csv')
```
## Key Functionality in Pandas
### Date and Time in Pandas
Generally, when doing data analysis, having a data and time can be helpful. In order to convert a dataframe containing times, we can use the ‘pd.to_datetime()’ function, which will convert the row into type of datetime64. We can subtract datetime64 values in order to get duration as well. 
### Data Visualization in Pandas
To visualize data in Pandas, we can use the plot() function with a dataframe or series along with the matplotlib.pyplot. With this function we can also specify the kind of plot (line, bar, histogram, scatter, etc.) and the titles of both the axes and the plot itself. For example:  
```python
import pandas as pd
Import matplotlib.pyplot as plt
df = pd.read_csv('data.csv')
df.plot(kind = ‘scatter’, x = ‘Time’, y = ‘Count’)
plt.show()
```
This produces an output like this:  
<img width="395" alt="Screen Shot 2023-11-07 at 6 44 28 PM" src="https://github.com/180D-FW-2023/Knowledge-Base-Wiki/assets/29986734/91a95a9c-ef71-4cb9-bca1-a784fd7417c7">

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

# Conclusion
This article outlines the basic functions of Pandas and should give readers an insight into how it may be applied to their data analysis needs. It shows how to manipulate data using pivot tables, how to isolate specific data types (such as date and time), and it specifies how to visualize the data using plots. 

# Introduction to Pandas
In the days of Big Data, there is more and more need for everyone to have basic data analysis skills. Pandas is a library in Python that makes analyzing and manipulating data much simpler than ever before. In this article, we will explore the process of setting up with Pandas along with common applications and functions.
## Setting Up with Pandas
### To install Pandas:
Run `pip install pandas` in your command line, assuming Python and pip are already installed.
### Creating a Pandas Dataframe
All of our analysis operation will be performed on a Pandas dataframe. We can create this in many ways, but the most common are either from a Python dictionary or from a spreadsheet.  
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

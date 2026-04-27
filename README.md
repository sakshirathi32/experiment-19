AIM

To study and implement real-world data analysis techniques using Python for analyzing COVID-19 pandemic data through data cleaning, preprocessing, aggregation, visualization, and trend analysis with the help of Pandas, NumPy, and Plotly.

THEORY

Data analysis is the process of collecting, cleaning, transforming, and interpreting data to obtain useful insights. In this experiment, a real-world COVID-19 dataset containing information about confirmed, recovered, and death cases across different countries and states was analyzed using Python libraries such as Pandas and NumPy.

The dataset was first preprocessed by removing unnecessary columns and converting the data into suitable formats like datetime and numerical types. New metrics such as active cases were also calculated from the existing data. Further analysis involved grouping, filtering, sorting, and aggregating the data to obtain country-wise and state-wise statistics.

To improve understanding, interactive visualizations such as choropleth maps were created using Plotly to show the worldwide spread of cases. Time-series analysis was also performed to study daily growth patterns and trends. This type of real-world data analysis is important for understanding disease spread, comparing different regions, and supporting better decision-making based on data.

ONE-LINE EXPLANATIONS OF FUNCTIONS USED
read_csv() – Loads data from a CSV file into a DataFrame
head() – Displays the first few rows of the dataset for quick checking
drop() – Removes unwanted columns from the dataset
info() – Shows details like column names, data types, and non-null values
astype() – Converts columns into suitable data types
max() – Finds the maximum value in a column, such as the latest date
groupby() – Groups data based on specific categories
sum() – Calculates total values within grouped data
reset_index() – Converts grouped indices back into normal columns
value_counts() – Counts how many times each unique value appears
nunique() – Returns the number of unique values in a column
unique() – Displays all distinct values in a column
fillna() – Replaces missing or null values in the dataset
sort_values() – Arranges data in ascending or descending order
iloc[] – Accesses data using integer-based positions
choropleth() – Creates an interactive map based on geographical data values
shape – Shows the number of rows and columns in the dataset
CONCLUSION

In this experiment, real-world COVID-19 data analysis was successfully performed using Python. The process included cleaning large datasets, calculating new metrics like active cases, analyzing region-wise statistics, studying time-based trends, and creating interactive visualizations. Overall, this experiment showed how data science techniques can be effectively used to understand real-world problems and generate meaningful insights for better decision-making.

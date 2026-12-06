# Sales-Analysis-Project
# Situation
AAL is a household name in the United States, known for its clothing business
since 2000. It caters to all groups— kids, women, men, and seniors. It has
opened branches in many states, metropolises, and tier-1 and tier-2 cities in the
United States. The business is booming, and the company is in expansion mode.
The company wants to get an in-depth understanding of its sales performance
so that it can make investment decisions.
# Task
As a data analyst, you are tasked to compile, analyze, and illustrate data findings
using charts, graphs, and other visual representations on the enclosed data to
derive meaningful insights and generate comprehensive reports.
Refer to the Sales.csv dataset to perform the task mentioned above.
# Actions
1. Prepare Data for Analysis
• Begin by importing necessary libraries
• Read the csv file and store it as a DataFrame named df
• Print the DataFrame df and determine its dimensions
• Check for missing values in the DataFrame
• Verify that there are no non-missing values in the DataFrame

2. Normalize Data for Analysis
• Create a new DataFrame called df_dataonly from the existing df
object
• Create a normalize object
• Invoke the fit_transform() method, and pass this newly created
object called df_dataonly and name the resulting object as
normalize_data.
• The normalize_data object is an ndarray of 2 columns and 7560
rows. The first column is the Unit, and the second column is the
Sales data. Normalization will scale the data in each column to a
range between 0 and 1.
• Check the min and max values of each column. Min should be 0.0
and max 1.0, for Unit and Sales column.
3. Visualize Overall Trends
• Plot the Date versus Unit and Date versus Sales line plot for the
entire season. Note the values of Unit and Sales are summed up
for each day.
4. Analyze Monthly Data
• Chunk this quarterly data into monthly data and perform the
analysis. For each month, get the sub-DataFrame, using the loc
feature of DataFrame, and pass the range by date.
5. Describe Data
• Describing the data will give you basic information such as count,
mean, std (standard deviation), min, max and the quartiles. You will
use the describe() command on the DataFrame to get it. All the
values are for the entire three-month period.
• For each of the three months, you can invoke describe() on df_oct,
df_nov, and df_dec.
6. Analyze Unit Data
• Unit Analysis
▪ You will use boxplots to visualize the distribution of
units sold for each month.
• Sales Analysis
▪ You will explore the distribution of sales revenue for
each month.
7. Explore Monthly Plots and Analysis
• Overall Unit and Sales figures
• Units sold in October, November, and December
• Sales numbers for October, November, and December
• Consolidated 3-month sales plot
8. Obtain a Comprehensive Snapshot
9. Analyze Statewise Sales in the United States
10. Conduct Groupwise Analysis
11. Explore Timewise Analysis
# Result
Build a data-driven report in JupyterLab Notebook. This interactive analysis will
uncover sales trends at different levels, utilizing visualizations to deliver
actionable insights. Empower AAL to optimize inventory, refine marketing
strategies, and maximize store performance through this analysis. The report
offers the flexibility to deep dive into specific areas like statewise sales, product
category performance, and seasonal variations.

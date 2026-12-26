# Overview

This project was created out of a desire to navigate and understand the job market more effectively. It delves into the top-paying and in-demand skills to help find optimal job opportunities for data analysts.

# The Questions

Below are the questions I want to answer in my project:

1. What are the skills most in demand for the top 3 most popular data roles?
2. How are in-demand skills trending for Data Analysts?
3. How well do jobs and skills pay for Data Analysts?
4. What are the optimal skills for data analysts to learn? (High Demand AND High Paying)

# Tools I Used
For my deep dive into the data analyst job market, I harnessed the power of several key tools:

- Python: The backbone of my analysis, allowing me to analyze the data and find critical insights.I also used the following Python libraries:
- Pandas Library: This was used to analyze the data.
- Matplotlib Library: I visualized the data.
- Seaborn Library: Helped me create more advanced visuals.
- Jupyter Notebooks: The tool I used to run my Python scripts which let me easily include my notes and analysis.
- Visual Studio Code: My go-to for executing my Python scripts.
- Git & GitHub: Essential for version control and sharing my Python code and analysis, ensuring collaboration and project tracking.

# Data Preparation and Cleanup

This section outlines the steps taken to prepare the data for analysis, ensuring accuracy and usability.

## Import & Clean Up Data
I start by importing necessary libraries and loading the dataset, followed by initial data cleaning tasks to ensure data quality.

```python
# Importing Libraries
import ast
import pandas as pd
import seaborn as sns
from datasets import load_dataset
import matplotlib.pyplot as plt  

# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()

# Data Cleanup
df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
df['job_skills'] = df['job_skills'].apply(lambda x: ast.literal_eval(x) if pd.notna(x) else x)
```

## Filter India Jobs
To focus my analysis on the India job market, I apply filters to the dataset, narrowing down to roles based in India.

```python
df_US = df[df['job_country'] == 'United States']
```

# The Analysis

## 1. What are the most in demand skills for the top 3 most popular data roles?

To find the most demanded skills for the top 3 most popular data roles. I filtered out those positions by which ones were the most popular, and got the top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills I should pay attention to depending on the role I'm targeting.

View my notebook with detailed steps here: [2_Skills_Demand.ipynb](2_Skills_Demand.ipynb)

### Visualize Data

```python
fig, ax = plt.subplots(len(job_titles), 1)

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head(5)[::-1]
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='dark:b_r')

plt.show()
```

### Results

![Visualization of Top Skills for Data Nerds](images/skill_demand.png)

*Bar graph visualizing the salary for the top 3 data roles and their top 5 skills associated with each.*

### Insights

- Python is a versatile skill, highly demanded across all three roles, but most prominently for Data Scientists (70%) and Data Engineers (61%).
- SQL is the most requested skill for Data Analysts and Data Scientists, with it in over half the job postings for both roles. For Data Engineers, Python is the most sought-after skill, appearing in 68% of job postings.
- Data Engineers require more specialized technical skills (Spark, AWS, Azure) compared to Data Analysts and Data Scientists who are expected to be proficient in more general data management and analysis tools (Excel, Tableau).

## 2. How are in-demand skills trending for Data Analysts?

To find how skills are trending in 2023 for Data Analysts, I filtered data analyst positions and grouped the skills by the month of the job postings. This got me the top 5 skills of data analysts by month, showing how popular skills were throughout 2023.

View my notebook with detailed steps here: [3_Skills_Trend.ipynb](3_Skills_Trend.ipynb)

### Visualize Data

```python
from matplotlib.ticker import PercentFormatter

df_plot = df_da_ind_percent.iloc[:,:5]
sns.lineplot(data=df_plot, dashes=False, palette='tab10', legend=False)

plt.gca().yaxis.set_major_formatter(PercentFormatter())

plt.show()
```

### Results

![Trending Top Skills for Data Analysts in India](images/skill_trends.png)

*Line graph visualizing the trending top skills for data analysts in India in 2023.*

### Insights

- SQL remains the most consistently demanded skill throughout the year, although it shows a gradual decrease in demand.
- Python showed an overall upward trend, increasing from around 38% in January to 44% in December, indicating growing demand for Python skills.
- Power BI experienced significant growth towards the end of the year, reaching approximately 35% in December, while Excel maintained relatively stable demand around 35–43%.

## 3. How well do jobs and skills pay for Data Analysts?

To identify the highest-paying roles and skills, I only got jobs in the India and looked at their median salary. But first I looked at the salary distributions of common data jobs like Data Scientist, Data Engineer, and Data Analyst, to get an idea of which jobs are paid the most.

View my notebook with detailed steps here: [4_Salary_Analysis.ipynb](4_Salary_Analysis.ipynb)

### Salary Analysis for Data Nerds

#### Visualize Data

```python
sns.boxplot(data=df_ind_top6, x='salary_year_avg', y='job_title_short', order=job_order)

ticks_x = plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()
```

#### Results

![Salary Distributions of Data Jobs in India](images/salary_analysis.png)

*Box plot visualizing the salary distributions for the top 6 data job titles.*

#### Insights

- Machine Learning Engineers have the widest salary range, reaching approximately $270K, indicating significant variation in compensation.
- Data Scientists and Data Engineers have relatively high median salaries, around $115K–$120K, compared to most other roles.
- Software Engineers and Senior Data Engineers show tightly clustered salary distributions, while outliers indicate a few individuals earning significantly above or below the typical range.

### Highest Paid & Most Demanded Skills for Data Analysts

Next, I narrowed my analysis and focused only on data analyst roles. I looked at the highest-paid skills and the most in-demand skills. I used two bar charts to showcase these.

#### Visualize Data

```python
fig, ax = plt.subplots(2, 1)  
# Top 10 Highest Paid Skills for Data Analysts
sns.barplot(data=df_da_top_pay, x='median', y=df_da_top_pay.index, hue='median', ax=ax[0], palette='dark:b_r')

# Top 10 Most In-Demand Skills for Data Analystsr')
sns.barplot(data=df_da_skills, x='median', y=df_da_skills.index, hue='median', ax=ax[1], palette='light:b')

plt.show()
```

#### Results

Here's the breakdown of the highest-paid & most in-demand skills for data analysts in India:
![The Highest Paid & Most In-Demand Skills for Data Analysts in India](images/highest_paid_&_in_demand.png)

*Two separate bar graphs visualizing the highest paid skills and most in-demand skills for data analysts in India.*

#### Insights

- The top graph shows specialized technical skills like Pyspark, Linux, Gitlab, MySQL, and PostgreSQL are associated with higher salaries, reaching up to $165K, suggesting that advanced technical proficiency can increase earning potential.
- The bottom graph highlights that foundational skills like Spark, Power BI, and Tableau are the most in-demand, with median salaries ranging from approximately $108K to $112K.
- High-paying skills differ from the most in-demand skills, suggesting that combining specialized technical skills with popular tools like Python, SQL, and Power BI can improve career opportunities.

## 4.What is the most optimal skill to learn for Data Analysts?

To identify the most optimal skills to learn ( the ones that are the highest paid and highest in demand) I calculated the percent of skill demand and the median salary of these skills. To easily identify which are the most optimal skills to learn.

View my notebook with detailed steps here: [5_Optimal_Skills.ipynb](5_Optimal_Skills.ipynb)

#### Visualize Data

```python
import matplotlib.pyplot as plt

df_plot = sns.scatterplot(data=df_new_plot, x='skill_percent', y='median_salary', hue='technology')

df_plot.annotate(
        txt,
        (x, y),
        xytext=offset,
        textcoords='offset points',
        fontsize=9,
        arrowprops=dict(arrowstyle='-', color='gray', lw=0.5)
    )
plt.show()
```

#### Results

![ Most Optimal Skills for Data Analysts in India](images/optimal_skill.png)

*A scatter plot visualizing the most optimal skills (high paying & high demand) for data analysts in India with color labels for technology.*

#### Insights
- `Programming` skills (colored blue) SQL, Python, and R are important programming skills, with SQL having the highest job demand (approximately 49%) and Python offering a median salary of around $96K.
- `Analyst Tools` (colored orange) like Looker, Power BI, Spark, Tableau, and PowerPoint offer the highest median salaries (approximately $108K–$111K), making analyst tools valuable for better-paying opportunities.
- `Cloud` services (colored green) like Azure, AWS, and Oracle have comparatively lower median salaries, while Spark-related `libraries` (colored red) and technologies show strong earning potential despite appearing in fewer job postings.

# What I Learned

Throughout this project, I deepened my understanding of the data analyst job market and enhanced my technical skills in Python, especially in data manipulation and visualization. Here are a few specific things I learned:

- Advanced Python Usage: Utilizing libraries such as Pandas for data manipulation, Seaborn and Matplotlib for data visualization, and other libraries helped me perform complex data analysis tasks more efficiently.
- Data Cleaning Importance: I learned that thorough data cleaning and preparation are crucial before any analysis can be conducted, ensuring the accuracy of insights derived from the data.
- Strategic Skill Analysis: The project emphasized the importance of aligning one's skills with market demand. Understanding the relationship between skill demand, salary, and job availability allows for more strategic career planning in the tech industry.

# Insights

This project provided several general insights into the data job market for analysts:

- Skill Demand and Salary Correlation: There is a clear correlation between the demand for specific skills and the salaries these skills command. Advanced and specialized skills like Python and Spark often lead to higher salaries.
- Market Trends: There are changing trends in skill demand, highlighting the dynamic nature of the data job market. Keeping up with these trends is essential for career growth in data analytics.
- Economic Value of Skills: Understanding which skills are both in-demand and well-compensated can guide data analysts in prioritizing learning to maximize their economic returns.

# Conclusion
This exploration into the data analyst job market has been incredibly informative, highlighting the critical skills and trends that shape this evolving field. The insights I got enhance my understanding and provide actionable guidance for anyone looking to advance their career in data analytics. As the market continues to change, ongoing analysis will be essential to stay ahead in data analytics.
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

![Visualization of Top Skills for Data Nerds](images\skill_demand.png)

### Insights

- Python is a versatile skill, highly demanded across all three roles, but most prominently for Data Scientists (70%) and Data Engineers (61%).
- SQL is the most requested skill for Data Analysts and Data Scientists, with it in over half the job postings for both roles. For Data Engineers, Python is the most sought-after skill, appearing in 68% of job postings.
- Data Engineers require more specialized technical skills (Spark, AWS, Azure) compared to Data Analysts and Data Scientists who are expected to be proficient in more general data management and analysis tools (Excel, Tableau).

## 2. How are in-demand skills trending for Data Analysts?

### Visualize Data

```python
from matplotlib.ticker import PercentFormatter

df_plot = df_da_ind_percent.iloc[:,:5]
sns.lineplot(data=df_plot, dashes=False, palette='tab10', legend=False)

plt.gca().yaxis.set_major_formatter(PercentFormatter())

plt.show()
```

### Results

![Trending Top Skills for Data Analysts in India](images\skill_trends.png)
*Bar graph visualizing the trending top skills for data analysts in India in 2023.*

### Insights
- SQL remains the most consistently demanded skill throughout the year, although it shows a gradual decrease in demand.
- Python showed an overall upward trend, increasing from around 38% in January to 44% in December, indicating growing demand for Python skills.
- Power BI experienced significant growth towards the end of the year, reaching approximately 35% in December, while Excel maintained relatively stable demand around 35–43%.
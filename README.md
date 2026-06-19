# Global-Life-Expectancy-Analysis-with-Clustering
This project explores global life expectancy trends using Python and publicly available data. It demonstrates data cleaning, exploratory data analysis, 
and visualisation techniques to uncover patterns across countries and continents, with a focus on the relationship between economic indicators and health outcomes.

## Objectives
- Clean and prepare the life expectancy dataset.
- Identify countries with the highest and lowest life expectancy.
- Examine trends in life expectancy over time.
- Explore the relationship between GDP and life expectancy.
- Compare life expectancy across regions or income groups.

## Skills demonstrated
- Python (Pandas, NumPy, Matplotlib, Plotly)
- Data cleaning
- Exploratory Data Analysis (EDA)
- Data visualisation
- Machine Learning  (Cluster analysis)

## Analysis Workflow
### Step 1
Import the dataset.

<img width="1280" height="536" alt="image" src="https://github.com/user-attachments/assets/105998af-342f-4230-b826-9bf9ac11be8d" />


### Step 2
Inspect: Shape, Data types, Missing values, Duplicate rows

<img width="1280" height="508" alt="image" src="https://github.com/user-attachments/assets/03514e01-5659-4774-a7a0-36a7c47fbb85" />

<img width="1280" height="286" alt="image" src="https://github.com/user-attachments/assets/d8a1dd94-dfcd-41d8-b89e-7c209c7d8b5e" />

<img width="1280" height="118" alt="image" src="https://github.com/user-attachments/assets/528f9972-8443-4b0f-ab00-f14287d9aa99" />

### Step 3
Clean the data: Remove duplicates, Handle missing values, Verify numeric columns

<img width="1280" height="565" alt="image" src="https://github.com/user-attachments/assets/35b84dfd-31e8-418f-a689-4d988f2380c4" />

### Step 4
Generate descriptive statistics: Mean life expectancy, Median, Minimum, Maximum 

(This is shown in the step above)

### Step 5
## Objectives Handling

Which countries have the highest life expectancy?

<img width="1280" height="413" alt="image" src="https://github.com/user-attachments/assets/ebb50d0a-b731-40e3-bd7f-72d33bef2ef8" />


Which have the lowest?

<img width="1280" height="339" alt="image" src="https://github.com/user-attachments/assets/c747727c-b37e-4969-a0f2-5cf12481e8da" />


How has life expectancy changed over time?
<img width="1280" height="257" alt="image" src="https://github.com/user-attachments/assets/2f83cb72-743e-4d53-b0e2-6e5d7f975579" />
<img width="1280" height="489" alt="image" src="https://github.com/user-attachments/assets/9ed88be5-b5a6-42d6-b330-2d6436aa9200" />


Looking at Gabon and India as case studies, Life Expectancy increases but later falls. Showing that although there is a general increase in 
life expectancy, some countries differ slightly at different points.
<img width="1280" height="171" alt="image" src="https://github.com/user-attachments/assets/33a30b2f-bd6c-44c9-963f-ce0c15527a68" />
<img width="500" height="495" alt="image" src="https://github.com/user-attachments/assets/76459a86-d344-4113-94bf-c51510733f19" />
<img width="500" height="495" alt="image" src="https://github.com/user-attachments/assets/b9ceefb8-0009-4023-9d02-6db46ce7d1e0" />



Does GDP per capita correlate with life expectancy?
<img width="1280" height="134" alt="image" src="https://github.com/user-attachments/assets/9f27640e-65d5-44aa-992f-ddd56dedef80" />
<img width="1280" height="471" alt="image" src="https://github.com/user-attachments/assets/bf0ff3e3-e6d6-4fbc-97dd-f29ccc3320bf" />

The correlation matrix was used to examine the pairwise relationships among the numerical variables in the Global Life Expectancy dataset. 
A strong positive correlation between GDP and life expectancy suggests that higher levels of economic development are generally associated 
with longer average lifespans. Conversely, variables such as adult mortality are expected to exhibit negative correlations with life expectancy 
The analysis provides an important exploratory step for identifying meaningful associations, detecting potential multicollinearity, and 
informing subsequent regression modelling and machine learning analyses.

Which continents have the highest average life expectancy?
<img width="1280" height="192" alt="image" src="https://github.com/user-attachments/assets/e1e1eeb8-3fc2-4913-b89b-e0475516b9ad" />
<img width="1280" height="536" alt="image" src="https://github.com/user-attachments/assets/678af49f-89b7-4b67-bb96-2c9a00fee0de" />


### Step 6
Machine learning (cluster analysis)
<img width="1280" height="302" alt="image" src="https://github.com/user-attachments/assets/297246c2-fdea-4798-8745-4f49f69bc7f2" />
<img width="1280" height="587" alt="image" src="https://github.com/user-attachments/assets/49cd32d5-bf3e-47ed-a260-52589038be07" />
<img width="1280" height="279" alt="image" src="https://github.com/user-attachments/assets/ac152696-8cc9-47c3-9029-12d92b7c2139" />
<img width="1280" height="229" alt="image" src="https://github.com/user-attachments/assets/4242a2a4-b607-4519-a3b4-51eec3832d49" />
The cluster analysis performed on the Global Life Expectancy dataset revealed three distinct groups of countries based on similarities 
in GDP per capita and life expectancy. These clusters represent data-driven global health–development strata, rather than 
arbitrary groupings. Interpreted as: Low GDP–Low Life Expectancy countries, Middle-income transitional countries and High GDP–High Life  
Expectancy countries. This pattern reflects a strong underlying socioeconomic gradient in population health outcomes, where economic 
Development is closely associated with improved longevity.



### Step 7 
Statistical analysis
<img width="1280" height="145" alt="image" src="https://github.com/user-attachments/assets/4344ce83-d218-437b-b49f-ab2d4f36f11d" />
<img width="1280" height="570" alt="image" src="https://github.com/user-attachments/assets/175d8454-8677-4bb0-982b-12dc09d38f08" />
<img width="1280" height="306" alt="image" src="https://github.com/user-attachments/assets/4ea8f5ce-f7c4-44e2-a7c1-9ca1190c1bd1" />

The one-way ANOVA produced an F-statistic of 31.48 with a p-value < 0.001, indicating statistically significant differences in mean life 
expectancy across the groups analysed. The null hypothesis of equal group means was therefore rejected. These findings suggest that life 
expectancy varies systematically between groups rather than by random chance, reinforcing the presence of substantial global health inequalities. 
When considered alongside the cluster analysis and the GDP–life expectancy relationship, the results provide strong evidence that socioeconomic and 
Regional factors play an important role in shaping population health outcomes. 

## Results of analysis
### Objective 1 (Highest/Lowest countries) 
Countries with the highest life expectancy were predominantly high-income nations with strong healthcare systems. In contrast, those with 
the lowest were concentrated in low-income regions with higher disease burdens and limited access to healthcare. 

### Objective 2 (Trends over time) 
Life expectancy shows a general upward trend over time, reflecting global improvements in healthcare access, vaccination, and disease control, 
although disparities persist across countries.

### Objective 3 (GDP relationship)
A strong positive relationship exists between GDP per capita and life expectancy (correlation of 0.58)

### Objective 4 (Regional differences) 
Significant variation in life expectancy is observed across countries, highlighting persistent global health inequalities.

## Conclusion
Overall, the combined use of exploratory data analysis, regression modelling, ANOVA, and clustering produced a comprehensive assessment of the dataset. 
The findings reinforce the close relationship between economic conditions and health outcomes while highlighting persistent disparities across countries. 
From a health data science perspective, this project illustrates how integrating statistical methods with machine learning techniques can uncover actionable insights, support evidence-based decision-making, and inform future research on global health and development.

### By Bisona Honora

# How efficient was AI-powered customer service compared to human customer service agents in terms of service time (minutes) during the first half of 2024?

## Content
- [Business Understanding](https://github.com/ainunjry/Portfolio_3_Customer_Service#business-understanding)
- [About the dataset](https://github.com/ainunjry/Portfolio_3_Customer_Service#about-the-dataset)
- [Tools](https://github.com/ainunjry/Portfolio_3_Customer_Service#data-sources)
- [Business Questions](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-questions)
- [Data Cleaning](https://github.com/ainunjry/Portfolio_3_Customer_Service#data-cleaning)
- [EDA-Correlation](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#exploratory-data-analysis---correlation)
- [EDA-Statistics and Data Distribution](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#exploratory-data-analysis---statistic)
- [Business Question no. 1-2](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-question-no-1-2)
- [Business Question no. 3, 4 & 5](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-question-no-3-4--5)
- [Business Question no.6](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-question-no6)
- [Business Question no.7-8](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-question-no-7---8)
- [Business Question no.9-10](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-questions-no-9---10)
- [SQL- Business questions No. 11, 12 & 13](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#sql--business-questions-no-11-12--13)
- [Key Insight](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#key-insight)
- [Scope & Boundaries](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#scope--boundaries)


## Business Understanding
This dataset was designed to evaluate customer service performance and the effectiveness of AI chatbot interactions in addressing service limitations compared to human agents. The key performance indicators (KPIs) include customer sentiment, customer satisfaction, response time (measured in minutes), and interaction costs. These metrics are used to assess service performance across different query types, device types, and regions, as well as to examine whether customer interactions require follow-up support. This analysis uses multiple dimensions to assess :
- The interaction cost effeciency handled by AI chatbot compared to human agent.
- How customer sentiment corresponds to customer satisfaction.
- The metric of response time and the correlation with interaction costs.

## About the dataset


#### Data descriptions
This dataset contains 10.000 records, with 13  columns as multiple dimensions. This analysis aims to identify service efficiency gaps and provide insights to enhance  customer experience and operational effectiveness.

#### Column informations

|Column        | Description| Data Type| 
|--------------|-----------|---------|
|interaction_id|Identifier for each interaction|Object|
|timestamp     |The interaction date           |Date  |
|query_type    |Customer inquiries            |Object|
|handled_by    |AI chatbot or human agent     |Object|
|response_time_min| Duration taken for interaction |Float|
|resolution_status| Resolved, Escalated and Pending|Object|
|customer_sentiment|Score of customer emotional intonation|Float|
|customer_satisfaction|Rating ranged 1 - 5|Interger|
|interaction_cost_usd|Operational cost in USD|Float|
|customer_id|Customer identifier|Object|
|region|States in U.S|Object|
|device_type|Type: Mobile, Desktop and Tablet|Object|
|follow_up_required|Boolean: TRUE or FALSE|Object|

#### Data Sources
The dataset was entitled customer_service_interactions.csv, retrived from www.kaggle.com.

## Tools
- Google - Colab
  [Click here to view G-Colab](https://github.com/ainunjry/Tools_Portfolio_3_Customer_Service_Performance/blob/main/C_S_T_Performance_Analysis.ipynb)
- Structure Query Language XAMPP phpmyadmin
  [Click here to view the queries](https://github.com/ainunjry/Tools_Portfolio_3_Customer_Service_Performance/blob/main/SQL%20Portfolio_3%20Customer%20service%20performance-BQ%2011%20-%2013.sql)
- Tableau Visualization
  [Click here to view the dashboard](https://github.com/ainunjry/Tools_Portfolio_3_Customer_Service_Performance/blob/main/Portfolio_3r.gif)

## Business Questions
1. How did average response time differ between AI and human agents?
2. How did customer sentiment vary between AI and human interactions?
3. How did customer satisfaction differ between AI and human agents?
4. Which query types took the longest time to handle for AI and human agents?
5. Was faster service associated with higher customer satisfaction?
6. How often did AI and human agents require customer follow-ups?
7. How did average interaction costs differ between AI and human agents?
8. Which device type was associated with longer response times?
9. Which query types generated the highest operational costs?
10. Which query types should be prioritized for human intervention?
11. Which query types had the highest unresolved interaction rates for AI and human agents?
12. Did lower interaction costs correspond to higher resolution rates?
13. How much response-time-in-minutes growth  that taken  by AI chatbot or human agent month over month?

[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)

### Data Cleaning

***Installing Pandas & Matplotlib.***
***& importing some libraries.***
````python
!pip install pandas
!pip install matplotlib
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from scipy import stats
````

***Creating dataframe variable & displaying first five rows.***
````python
df = pd.read_excel('customer service interactions.xlsx')
f = pd.DataFrame(df)
df.head()
````

***Dsplaying columns, data type, size and statistics.***
````python
df.info()
df.shape
df.describe(include='all')
````

***Identifying missing values.***
````python
df.isnull().sum()
````
- Output:
  
  dtype: int64

***Creating another variable dataframe***
````python
df1 = df.copy()
df1.head(2)
````

***Transforming timestamp into yyyy-mm-dd***
````python
df1['timestamp'] = pd.to_datetime(df1['timestamp']).dt.strftime('%Y-%m-%d')
df1['timestamp'] = pd.to_datetime(df1['timestamp'])
df1['timestamp'] = df1['timestamp'].dt.to_period('D')
````

***Identifying unique values.***
````python
df1['region'].unique()
````

***Identifying duplicated rows.***
````python
df1.duplicated().sum()
````
- Output:

np.int64(0)


#### Exploratory Data Analysis - Correlation

***Identifying multi-column-correlation multi-columns by query types.***
````python
group = df1.groupby('query_type')[['response_time_min','customer_sentiment','customer_satisfaction','interaction_cost_usd']].corr()
group
````
- Output :

![Corr](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/CORR_GROUPBY.png)

***Measuring evidence strength and  significant correlation.***
````python
pearson_coef,p_value = stats.pearsonr(df1['response_time_min'],df1['interaction_cost_usd'])
print(f'Correlation = {pearson_coef}, \n p_value = {p_value}')
````
- Output :

   - Correlation = 0.6367555127131183, 
   - p_value = 0.0

****Interpretation :****
- Relationship between response_time_min and Interaction_cost_usd columns had stronger correlation
across all columns above, grouped by either in one or two columns.
It appeared strong correlation (r = 0,636) and weak evidence that they are significantly strong (p_value = 0.0).

[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)

#### Exploratory Data Analysis - Statistics

***Creating function to measure statistics.***
````python
def service(a,b):
  md = a[b].median()
  me = a[b].mean()
  std = a[b].std()
  sk = a[b].skew()
  cv = (std/me)*100

  print(f'Median : {md}, \n Mean : {me}, \n Standard Deviasi : {std}, \n Skewness : {sk}, \n Coefficient of Variation : {cv}')
````

***Displaying statistics : response_time_min column***
````python
service(df1,'response_time_min')
````
- Output:
   - Median : 2.55, 
   - Mean : 4.302933, 
   - Standard Deviasi : 3.4822492664233904, 
   - Skewness : 0.7931080576952825, 
   - Coefficient of Variation : 80.92734110485546

***Visualizing data distribution by KDE Plot.***
````python
plt.figure(figsize=(4,4))
sns.kdeplot(data=df1,x ='response_time_min',fill=True, color='brown')
plt.title('Data Distribution of Respond Time in minutes')
plt.xlabel('response_time_min')
plt.show()
````

- Output :


![KDE_response_time](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/KDE_RESPONSE.png)

****Interpretation :****
- Response_time_min column had moderately reght skewed data distribution, the mean response_time
    of 4,30 is higher than median (2,55), largely due to small group of high values in minutes, they are over 15 minutes,
    therefore the median provided representative view of typical response_time in minutes.
    Based on standard deviation (3.48), the data generated dispersion around the mean (4.30).


***Custumer_sentiment-column & visualizing data distribution by KDE Plot.***
````python
service(df1,'customer_sentiment')
````
- Output :
  - Median : 0.35, 
  - Mean : 0.350261, 
  - Standard Deviasi : 0.29651676866310045, 
  - Skewness : -0.09762720700895951, 
  - Coefficient of Variation : 84.65594761138135

````python
plt.figure(figsize=(4,4))
sns.kdeplot(data=df1,x='customer_sentiment', fill=True,color='orange')
plt.title('Data Distribution of Customer sentiment')
plt.xlabel('customer sentiment')
plt.show()
````


Output :

![KDE_C-Sentiment](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/KDE_SENTIMENT.png)


****Interpretation :****
- Customer_sentiment data distribution was normal, the chart visualized bell-shaped curve, with
skewness ( -0.09762720700895951)  between -0,5 and 0,5 , moreover the median was similar with the mean.
The standard deviation (0.296) indicated the data points widely dispersed from the mean (0.35),
some points suggested negative values.


***Customer_satisfaction-column & visualizing data distribution by KDE Plot.***

````python
service(df1,'customer_satisfaction')
````

- Output :
   - Median : 3.0, 
   - Mean : 3.2863, 
   - Standard Deviasi : 1.0085802067278677, 
   - Skewness : -0.3176336089669885, 
   - Coefficient of Variation : 30.690448429171642

````python
plt.figure(figsize=(4,4))
sns.kdeplot(data=df1,x ='customer_satisfaction',fill=True, color='green')
plt.title('Data Distribution of customer satisfaction')
plt.xlabel('customer satisfaction')
plt.show()
````


- Output :


![Kde_c_satisfaction](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/KDE_SATISFACTION.png)


****Interpretation :****
- Customer_satisfaction data distribution indicated normal (-0.3176336089669885), it had five sub-population-data
ranged from 1 - 5, therefore a high standard deviation (1.008) suggested that the data exhibited considerable variability around the mean.


***Interaction_cost_usd-column & visualizing data distribution by KDE Plot.***
````python
service(df1,'interaction_cost_usd')
````

- Output :
   - Median : 5.04, 
   - Mean : 5.022155000000001, 
   - Standard Deviasi : 2.504917696700177, 
   - Skewness : -0.012433533046352729, 
   - Coefficient of Variation : 49.87734740764028
 
````python
plt.figure(figsize=(4,4))
sns.kdeplot(data = df1, x='interaction_cost_usd', fill=True, color ='blue')
plt.title('Data distribution of interaction cost')
plt.xlabel('interaction cost')
plt.show()
````


- Output :


![KDE_Interaction cost](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/KDE_COST.png)


****Interpretation****
- Interaction_cost_usd had two-sub population data as visualized by KDE plot chart, its data distribution
 was normal ( -0.012433533046352729 ), the mean and median were similar ( 5,04 and 5,02) that represented a view of    typical interaction_cost_usd. Based on the standard deviation (2.50491) and coefficient of variation (49.87%),
 the data'd shown dispersion around the mean.


[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)


****Outliers****

***Creating function to identify outliers.***
````python
def outliers_cs (c,d):
  Q1 = c[d].quantile(0.25)
  Q3 = c[d].quantile(0.75)
  IQR = Q3 - Q1
  Lower = Q1 - (1.5 * Q1)
  Upper = Q3 + (1.5 * Q3)

  out = c[d][(c[d]<Lower) | (c[d]>Upper)]
  No_out = c[d][(c[d]>=Lower) & (c[d]<=Upper)]

  print(f'Quartile_1 : {Q1}')
  print(f'Quartile_3 : {Q3}')
  print(f'Lower : {Lower}')
  print(f'Upper : {Upper}')
  print(f'Number of outliers : {len(out)}')
  print(f'Outliers : {out}')
  print(f'Number of No_outliers : {len(No_out)}')
  print(f'No outliers found : {No_out}')
````

***Identifying Outliers: customer_satisfaction-column.***

````python
outliers_cs(df1,'customer_satisfaction')
````

- Output :
   - Quartile_1 : 3.0
   - Quartile_3 : 4.0
   - Lower : -1.5
   - Upper : 10.0
   - Number of outliers : 0
   - Outliers : Series([], Name: customer_satisfaction, dtype: int64)
   - Number of No_outliers : 10000
   - No outliers found :
   - 0       3
   - 1       4
   - 2       2
   - 3       3
   - 4       2
   -  ..
   - 9995    3
   - 9996    5
   - 9997    4
   - 9998    4
   - 9999    4
   - Name: customer_satisfaction, Length: 10000, dtype: int64

***Identifying response_time_min-column outliers.***

````python
outliers_cs(df1,'response_time_min')
````

- Output :
    - Quartile_1 : 1.45
    - Quartile_3 : 7.0725
    - Lower : -0.7249999999999999
    - Upper : 17.68125
    - Number of outliers : 0
    - Outliers : Series([], Name: response_time_min, dtype: float64)
    - Number of No_outliers : 10000
    - No outliers found :
    - 0        1.88
    - 1        1.09
    - 2        1.13
    - 3        1.12
    - 4        9.85
    -   ...  
    - 9995     3.65
    - 9996    10.07
    - 9997     1.89
    - 9998     1.68
    - 9999     6.00
    - Name: response_time_min, Length: 10000, dtype: float64

****Interpretation :****
- From the quartile calculation above, it suggested that none of outliers found in response_time_min
and customer_satisfaction column.


***Creating bins and labels to group response_time column & identifying the min and max values.***

````python
res = np.linspace(min(df1['response_time_min']),max(df1['response_time_min']),6)
menit = [0.2,1.6,4.1,8.6,13.1,17.5]
labels = ['Quick','Brief','Moderate','Extended','Intensive']
print(menit)
print(labels)
````

- Output :
   - [0.2, 1.6, 4.1, 8.6, 13.1, 17.5]
   - ['Quick', 'Brief', 'Moderate', 'Extended', 'Intensive']

***Applying bins and labels to create new column.***
  
````python 
df1['response_time_group'] = pd.cut(df1['response_time_min'],
                  bins = menit,
                  labels = labels,
                  include_lowest = True)
````

***Checking 'response_time_group' column , should it have missing values.***
````python
df1['response_time_group'].isna().sum()
````
- Output :
  np.int64(0)

***Creating function to check unique, minimal & maximal values for each category in response time group from response_time_min columns***

````python
def res_time(g):
  x = df1.loc[df1['response_time_group'] == g,'response_time_min'].unique()
  y = x.min()
  z = x.max()
  print(f'Unique values :{x}')
  print()
  print(f'min-{g} : {y}')
  print()
  print(f'max-{g} : {z}')
````

[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)


#### Business question no. 1-2
---

****1. How did average response time differ between AI and human agents?****
****2. How did customer sentiment vary between AI and human interactions?****

***Identifying customer sentiment-satisfaction, response time on average, and number of interacions by AI,human agent, and resolution status.***

````python
group1 = df1.groupby(['handled_by','resolution_status']).agg(
                                                              {'customer_sentiment':'mean',
                                                               'customer_satisfaction':'mean',
                                                               'response_time_min':'mean',
                                                               'interaction_id':'count'}).rename(columns = {'customer_sentiment':'c_sentiment',
                                                                                                              'customer_satisfaction':'c_satisfaction',
                                                                                              'response_time_min':'response_minute'}).reset_index()
group1
````

- Output :


![BQ1-2](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ1-2.png)


****Interpretation :****

- " How did average response time differ between AI and human agents? "
   - Average response time handled by AI Chatbot differed significantly with human agent, the table above
suggested the AI chatbot average rate lower than 1.6 minutes , contrast with human agent at over 6 minutes.

- " How did customer sentiment vary between AI and human interactions? "
   - Customer sentiment unresolved and resolved inquiries handled by AI Chatbot averaged lower at 0.30 than Human agent at over 0.38.


	#### Business question no. 3, 4 & 5
	---
	3. How did customer satisfaction differ between AI and human agents?
	4. Which query types took the longest time to handle for AI and human agents?
	5. Was faster service associated with higher customer satisfaction?
	
	***Identifying customer sentiment-satisfaction, response time on average by AI Chatbot and human agent.***
	````python
	group2 = df1.groupby(['handled_by','query_type']).agg({'customer_sentiment':'mean',
	                                                 'customer_satisfaction':'mean',
	                                                 'response_time_min':'mean'}).reset_index()
	group2
	````
	
	- Output :
	
	
	![BQ.3,4 & 5](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ.3-4-5.png)
	
	
	****Interpretation :****
	
	- " How did customer satisfaction differ between AI and human agents? "
	   - It appeared that  customer satisfaction averaged relatively similar across query types, ranging 3.2 - 3.3
	regardless handled by AI Chatbot or human agent.
	
	- " Which query types took the longest time to handle for AI and human agents? "
	  - Billing question handled by AI Chatbot took the average time for 1.54 minutes,
	as well as the customer with billing question handled by human agent for 7.16 minutes on average.
	
	- " Was faster service associated with higher customer satisfaction? "
	  - The duration of both service was obviously insignificantly associated with average  customer satisfaction that was relatively rather similar between both,
	nevertheless the responsed duration of human agent , two - three times longer than AI chatbot. The answer was No.
	
	[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)


#### Business question no.6
---

****How often did AI and human agents require customer follow-ups?****

***Identifying interaction - volumes with or without follow-ups by AI chatbot and human agent.***
````python
np.round(pd.crosstab(df1['handled_by'],df1['follow_up_required'],normalize = 'index')*100,2)
````

- Output :


![BQ6](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ.6.png)


****Interpretation :****
- Some customer inquiries needs follow-ups, the difference of  volume between AI Chatbot - human agent with and without
follow ups roughly 61% , the volume that either AI chatbot and Human agent needed folloe ups was relatively similar at 19%.


#### Business question no. 7 - 8
---

7. How did average interaction costs differ between AI and human agents?
8. Which service channel or device type was associated with longer response times?


***Identifying customer sentiment,satisfaction and interaction cost grouped by handled by amd response time group.***
````python
group3 = df1.groupby(['handled_by','response_time_group']).agg({'customer_sentiment':'mean',
                                                               'customer_satisfaction':'mean',
                                                                'interaction_cost_usd':'mean'}).rename(columns={'customer_sentiment':'cst_sentiment',
                                                                                                                'customer_satisfaction': 'cst_satisfaction',
                                                                                                                'interaction_cost_usd':'cost_usd'}).reset_index('handled_by')

group3
````

- Output :


![BQ7](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ7.png)



***Identifying maximal response time duration handled by AI chatbot.***
````python
max_AI = df1.loc[df1['handled_by'] == 'AI Chatbot','response_time_min'].max()
max_AI
````

- Output :
  - 4.02


****Interpretation :****
- Response_time in minutes group :
     - Quick = 0.2 - 1.6 minutes
     - Brief = 1.61 - 4.1 minutes
     - Moderate = 4.2 - 8.6 minutes
     - Extended = 8.61 - 13.09 minutes
     - Intensive = 13.11 - 17.15 minutes
 
  - Interactions handled by AI Chatbot recorded generated the longest response_time at 4.1 minutes ( brief response time
group), contrast to human agent ranging the longest time between 8.6 - 17.15 minutes (extended and intensive response
time group).
It was substantially related to average interaction cost, interactions handled by AI chatbot spent average cost roughly
at $3, over two times lower than human agent at around $6.5 - $7.


****8. Which device type was associated with longer response times?****

***Identifying average response time, interaction volume, and total interaction cost grouped by handled by, device and query types.***

````python
group_4 = df1.groupby(['handled_by','device_type','query_type']).agg({'response_time_min':'mean',
                                                                      'interaction_id':'count',
                                                                       'interaction_cost_usd':'sum'}).rename(columns={'response_time_min':'resp_tm_m',
                                                                                                                     'interaction_id':'Interaction',
                                                                                                                     'interaction_cost_usd':'Intrc_cost'}).reset_index('handled_by')
group_4
````

- Output :

![BQ8](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ8.png)


****Interpretation :****
- The Billing question with mobile device recorded the longest average response time
   handled by AI chatbot  for  1.5 minutes, and interaction with the longest
   average response time handled by human agent generated
   from  billing queston with desktop device for 7.5 minutes.

  [Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)


#### Business questions No. 9 - 10
---

****9.Which query types generated the highest operational costs?****

****10.Which query types should be prioritized for human intervention?****

***Identfying interaction volume, average response time, and total interaction cost grouped by handled by and query types.***

````python
Group_5 = df1.groupby(['handled_by','query_type']).agg({'interaction_id':'count',
                                                        'response_time_min':'mean',
                                                        'interaction_cost_usd':'sum'}).reset_index()
Group_5
````

- Output :


![BQ.9-10](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3_BQ.9-10.png)


****Interpretation :****

- " Which query types generated the highest operational costs? "
    - The product information query type handled by AI ($2603) chatbot generated
    the highest operational costs ,on the other hand ,the billing questions
    type ($6240) generated the highest spent handled by human agent.

- " Which query types should be prioritized for human intervention? "
    - The query type took the longer time on average for 7.1 minutes
    and spent the higher cost around  $6240  was billing questions,
    Human must systemize billing question structure
    to reduce the duration and cost.


[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)



#### SQL- Business questions No. 11, 12 & 13
---

****Structure Query Language****

11. Which query types had the highest unresolved interaction rates for AI and human agents?
12. Did lower interaction costs correspond to higher resolution rates?
13. How much response-time-in-minutes growth  that taken  by AI chatbot or human agent month over month?

***"Which query types had the highest unresolved interaction rates for AI and human agents?"***
```sql
WITH q_type AS(
SELECT
query_type,
interaction_id,
(COUNT(CASE WHEN handled_by = 'AI Chatbot' AND resolution_status = 'Resolved' THEN interaction_id END))/10000 AS Resolved_by_AI,
(COUNT(CASE WHEN handled_by = 'AI Chatbot' AND `resolution_status`IN ('Pending','Escalated') THEN `interaction_id` END))/10000 AS Unresolved_by_AI,
(COUNT(CASE WHEN handled_by ='AI Chatbot' THEN interaction_id END))/10000 AS Handled_by_AI,
(COUNT(CASE WHEN handled_by = 'Human Agent' AND `resolution_status`IN ('Resolved') THEN `interaction_id` END))/10000 AS Resolved_by_Human,
(COUNT(CASE WHEN handled_by = 'Human Agent' AND `resolution_status`IN ('Pending','Escalated') THEN `interaction_id` END))/10000 AS Unresolved_by_Human,
(COUNT(CASE WHEN handled_by ='Human Agent' THEN interaction_id END))/10000 AS Handled_by_Human
FROM service
GROUP BY `query_type`
),

percentage AS(
SELECT
interaction_id,
ROUND((Resolved_by_AI * 100),1) AS Of_Resolved_by_AI,
ROUND((Unresolved_by_AI * 100),1) AS Of_Unresolved_by_AI,
ROUND((Handled_by_AI * 100),1) AS Of_Interaction_by_AI,
ROUND((Resolved_by_Human * 100),1) AS Of_Resolved_by_Human,
ROUND((Unresolved_by_Human * 100),1) AS Of_Unresolved_by_Human,
ROUND((Handled_by_Human * 100),1) AS Of_Interaction_by_Human
FROM q_type
)
    
SELECT
query_type,
b.Of_Resolved_by_AI,
b.Of_Unresolved_by_AI,   
b.Of_Interaction_by_AI,
b.Of_Resolved_by_Human,
b.Of_Unresolved_by_Human,    
b.Of_Interaction_by_Human
FROM q_type a JOIN percentage b ON a.interaction_id = b.interaction_id
GROUP BY a.query_type
ORDER BY b.Of_Interaction_by_Human DESC;
```

- Output :

![BQ11](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3%20BQ.11.png)


****Interpretation :****
- The fourth column  from left: of_Interaction by AI (Total interaction volume handled by AI)
- The first column  from right: of_Interaction by Human (Total interaction volume handled by Human)
- Password reset query type accounted for the highest unresolved interaction rate at 2.6%, meanwhile
it came to  interactions handled by human agent  were billing question and  account update at 1.9% for each.



***"Did lower interaction costs correspond to higher resolution rates?"***
```sql
WITH cost AS(	
SELECT	
    interaction_id,	
    COUNT(interaction_id) Of_interactions,	
    resolution_status,	
  CASE	
      WHEN handled_by ='AI Chatbot' AND resolution_status = 'Resolved' THEN 'Resolved by AI'	
      WHEN handled_by ='Human Agent' AND resolution_status = 'Resolved' THEN 'Resolved by Human'	
      ELSE 'Unresolved by AI & Human'	
   END AS Interaction_handled_by,	
   interaction_cost_usd	
FROM service	
GROUP BY Interaction_handled_by	
),	
res AS(	
SELECT	
    interaction_id,	
    Of_interactions/10000 AS rate	
FROM cost	
)	
	
SELECT	
a.Interaction_handled_by,	
a.Of_interactions,	
ROUND((b.rate * 100),0) AS Resolution_rate,	
a.interaction_cost_usd	
FROM cost a JOIN res b ON a.interaction_id = b.interaction_id	
GROUP BY a.Interaction_handled_by	
ORDER BY Resolution_rate DESC;	
```


- Output :


![BQ12](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3%20BQ%2012.png)



****Interpretation :****
- No, the  lower resolution rate corresponded to the lower interaction costs , the resolution rate equal or less than 35% generated interaction costs around $2.7 - 2.8, lower than $7.26 - interaction-cost, handled by human with 40%-resolution rate.



***"How much response-time-in-minutes growth  that taken  by AI chatbot or human agent month over month?"***

****Query response-time AI chatbot analysis****
```sql
WITH month1 AS(
SELECT
  interaction_id,
  ROUND(AVG(response_time_min),2) AS response_time_min_AI,
  handled_by,
  CASE
     WHEN MONTH(timestamp) = 1 THEN 1
     WHEN MONTH(timestamp) = 2 THEN 2
     WHEN MONTH(timestamp) = 3 THEN 3
     WHEN MONTH(timestamp) = 4 THEN 4
     WHEN MONTH(timestamp) = 5 THEN 5
     ELSE 6
     END AS Month
FROM service
WHERE handled_by = 'AI Chatbot'
GROUP BY Month
),
CTE AS(
SELECT
    interaction_id,
    Month,
    ROUND(LAG(response_time_min_AI) OVER(ORDER BY Month),2) AS prev_response_time_AI
FROM month1
)
```

****Query response-time human agent analysis****
```sql
WITH month1 AS(
SELECT
  interaction_id,
  ROUND(AVG(response_time_min),2) AS response_time_min_human,
  handled_by,
  CASE
     WHEN MONTH(timestamp) = 1 THEN 1
     WHEN MONTH(timestamp) = 2 THEN 2
     WHEN MONTH(timestamp) = 3 THEN 3
     WHEN MONTH(timestamp) = 4 THEN 4
     WHEN MONTH(timestamp) = 5 THEN 5
     ELSE 6
     END AS Month
FROM service
WHERE handled_by = 'Human agent'
GROUP BY Month
),
CTE AS(
SELECT
    interaction_id,
    Month,
    ROUND(LAG(response_time_min_human) OVER(ORDER BY Month),2) AS prev_response_time_human
FROM month1
)
```


- Output :


![BQ13](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/P_3%20BQ_13.png)



****Interpretation :****
- An average response-time growth taken by AI chatbot briefly improved in  March by 0.02 seconds before slowing down with duration by  0.01 - 0.02 seconds in following months. In contrast,  human agent, showed  faster average growth in  March and May by 0.19 - 0.20 seconds, though they also experienced more slowdown  by 0.25 and 0.28 seconds.


#### Key Insight
- The dataset analysis confirms that AI chatbot outperformed human agent in key efficiency metrics,
achieving 3 - 4 times shorter in average response time (in minutes) and cutting interaction-cost  nearly in half.
While interactions handled by human agent yielded slightly higher customer setiment - averaging  0.09 -0.12 points.
This variable had no significant relationship on overall customer satisfaction ratings, which hovered around
3.2 - 3.3 points for both segments.
Furthermore response-time growth had yet to demonstrate a meaningful divergence month-over-month, 
remaining within a 17 -to-26 second margin.

- A critical question arises : do these numbers definitely  prove 
that AI can entirely replace human agent?
To answer this, examining several key perspectives needed.

- Customer service is about more than just delivering appropriate or standard responses.
In navigating complex cases, emotionally charged customers, negotiations, critical decisions
and high-stake complaints requires genuine empathy, active listening and ability to read the line
for abiguous queries. These nuanced interpersonal skills remain a significant hurdle for current
AI technology.

- AI is undeniably essential for resolving, routine, technical and repetitive queries
with speed and consistency.
However customer service management in many organizations extends for 
building trust, showing goodwill and safeguarding brand credibility, ensuring
customers feel genuinely heard and valued.
In essence, human agents remain indispensable when handling sensitive,
emotional and urgent situations.



#### Scope & Boundaries
- Due to limitation in tableau version, I have provided visualization in GIF and MP4 format to ensure concice dashboard view.


[Back to content](https://github.com/ainunjry/Portfolio_3_Customer_Service#content)


- [Click here to view portfolio-1, "E-commerce"](https://github.com/ainunjry/Portfolio1_E-commerce)

- [Click here to view portfolio-2, "Food deliveries"](https://github.com/ainunjry/Portfolio_2_Food_Deliveries)











  












  












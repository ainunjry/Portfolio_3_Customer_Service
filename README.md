# How efficient was AI-powered customer service compared to human customer service agents in terms of service time (minutes) during the first half of 2024?

## Content
- [Business Understanding](https://github.com/ainunjry/Portfolio_3_Customer_Service#business-understanding)
- [About the dataset](https://github.com/ainunjry/Portfolio_3_Customer_Service#about-the-dataset)
- [Tools](https://github.com/ainunjry/Portfolio_3_Customer_Service#data-sources)
- [Business Questions](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#business-questions)
- [Data Cleaning](https://github.com/ainunjry/Portfolio_3_Customer_Service#data-cleaning)
- [EDA-Correlation](https://github.com/ainunjry/Portfolio_3_Customer_Service/blob/main/README.md#exploratory-data-analysis---correlation)

## Business Understanding
This dataset was designed to evaluate customer service performance and the effectiveness of AI chatbot interactions in addressing service limitations compared to human agents. The key performance indicators (KPIs) include customer sentiment, customer satisfaction, response time (measured in minutes), and interaction costs. These metrics are used to assess service performance across different query types, device types, and regions, as well as to examine whether customer interactions require follow-up support. This analysis uses multiple dimensions to assess :
- The interaction cost effeciency handled by AI chatbot compared to human agent.
- How customer sentiment corresponds to customer satisfaction.
- The metric of response time and the correlation with interaction costs.

## About the dataset


#### Data descriptions
This dataset contains 50.000 records, with 13  columns as multiple dimensions. This analysis aims to identify service efficiency gaps and provide insights to enhance  customer experience and operational effectiveness.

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
  [Click here to view the queries](
- Tableau Visualization
  [Click here to view the dashboard](https://github.com/ainunjry/Tools_Portfolio_3_Customer_Service_Performance/blob/main/Portfolio_3r.gif)

## Business Questions
1. How did average response time differ between AI and human agents?
2. How did customer sentiment vary between AI and human interactions?
3. How did average response time differ between AI and human agents?
4. Which query types took the longest time to handle for AI and human agents?
5. Was faster service associated with higher customer satisfaction?
6. How often did AI and human agents require customer follow-ups?
7. How did average interaction costs differ between AI and human agents?
8. Which device type was associated with longer response times?
9. Which query types generated the highest operational costs?
10. Which query types should be prioritized for human intervention?
11. Which query types had the highest unresolved interaction rates for AI and human agents?
12. Did lower interaction costs correspond to higher resolution rates?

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

***Dsplaying columns, data type, size and statistic.***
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

****Interpretation****
- Relationship between response_time_min and Interaction_cost_usd columns had stronger correlation
across all columns above, grouped by either in one or two columns.
It appeared strong correlation (r = 0,636) and weak evidence that they are significantly strong (p_value = 0.0).

#### Exploratory Data Analysis - Statistic

***Creating function to measure statistic.***
````python
def service(a,b):
  md = a[b].median()
  me = a[b].mean()
  std = a[b].std()
  sk = a[b].skew()
  cv = (std/me)*100

  print(f'Median : {md}, \n Mean : {me}, \n Standard Deviasi : {std}, \n Skewness : {sk}, \n Coefficient of Variation : {cv}')
````

***Displaying statistic : response_time_min column***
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

****Interpretation****
- Response_time_min column had moderately reght skewed data distribution, the mean response_time
    of 4,30 is higher than median (2,55), largely due to small group of high values in minutes, they are over 15 minutes,
    therefore the median provided representative view of typical response_time in minutes.
    Based on standard deviation (3.48), the data generated dispersion around the mean (4.30)

  












  












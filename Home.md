# DSA3101 Group 13 Project Wiki


## Project Overview


### Business Question 1: 


### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns?

**Data and Analysis:** We analyzed historical data on customer interactions with marketing campaigns, including email open rates, click-through rates, and social media engagement. Statistical methods such as correlations and logistic regression were used to identify the strongest predictors of engagement.

**Key Insight:** Session duration, previous loyalty (poutcome), and the time since the last contact (pdays) were found to strongly correlate with customer engagement. Customers who had longer session durations, a history of loyalty, and more recent interactions were more likely to engage with marketing campaigns.

**Business Impact:** To increase customer engagement, the business should focus on strategies to encourage longer sessions, maintain customer loyalty, and ensure timely follow-ups to keep engagement levels high. This analysis also helps to identify and establish relevant key performance indicators (KPIs) to track customer engagement over time, optimizing resource allocation and minimizing inefficiencies.


### Business Question 3: 


### Business Question 4: 


### Business Question 5: How could real-time segmentation enhance the accuracy of our marketing campaigns?

**Data and Analysis:** Traditional customer segmentation is based on static data, where updates happen periodically, such as every month or quarter. This can lead to outdated targeting, missed opportunities, and inefficient marketing efforts. On the other hand, real-time segmentation continuously updates customer profiles as new transactions, behaviours, and engagement data come in, ensuring more accurate and timely targeting.

**Key Insight:** Real-time segmentation dynamically updates customer groups based on their latest behaviour, transactions, and interactions. This allows banks to quickly recognise shifts in customer needs and preferences, which makes their marketing efforts more precise and effective.

**Business Impact:** For example, if a customer who usually makes small, routine purchases suddenly starts spending large amounts internationally, they can be moved to a "High-Value Customer" segment. As a result, the bank can immediately offer them exclusive credit card perks or investment opportunities, rather than generic promotions that might not be relevant anymore. By delivering more timely and personalised offers, banks can improve customer engagement, satisfaction, and conversion rates.


### Business Question 6: 


### Business Question 7: 


### Business Question 8: 


### Business Question 9: 


### Business Question 10: How can we predict and minimise customer churn?
**Data and Analysis:** The first model used a banking customer churn dataset with actual labels, prioritising recall due to the high churn costs. Age and number of products are key predictors. The second model, trained on the UCI Credit Card dataset, required assumed churn definitions. Customer churns if they:

- Have had no payments for the last two months
- Have decreased card usage over the past three months
- Make large, sudden payments to settle their debt.

Bill amounts were the strongest predictors. Lacking labels, we balanced recall and F1. Both models use Random Forest.

**Key Insight:** Older customers and those with fewer products are more likely to churn, requiring targeted retention efforts. Customers with higher outstanding credit balances are also more likely to churn.

**Business Impact:** To reduce churn, the bank should focus on older customers, single-product users, and those with high outstanding balances, providing personalised support and incentives.



## Insights and Business Impact


## Recommendations


## Conclusion and Next Steps



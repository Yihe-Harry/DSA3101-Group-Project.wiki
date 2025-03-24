# DSA3101 Group 13 Project Wiki

## 1) Project Overview

**Objective:**
This project aims to develop an Artificial Intelligence (AI)-driven system using Machine Learning (ML) techniques to create personalised marketing campaigns for a bank. By leveraging customer data, the system seeks to enhance engagement, boost conversion rates, and optimise marketing resource allocation, improving the bank’s overall marketing Return on Investment (ROI).

**Problem Statement:**
The bank’s marketing efforts are inefficient due to the underutilisation of customer data. These strategies fail to effectively engage customers, resulting in suboptimal engagement and conversions. Hence, this project aims to utilise the large amounts of data available to segment customers, predict their needs, and personalise marketing campaigns to enhance engagement.

**Industry Context:**
Personalised marketing is essential for customer retention and acquisition in today's competitive banking industry. Customers are now expecting banks to develop personalised banking experience for them. Hence, banks must move beyond traditional, one-size-fits-all strategies to data-driven approaches that cater to individual customer preferences. Properly leveraging customer data is crucial for staying competitive and ensuring sustained growth in a crowded market.

**Why It’s a Problem:**
Ineffective marketing strategies lead to wasted resources, lower engagement, and missed opportunities. By not using customer data effectively, the bank is failing to target the right people with the right messages, which directly impacts marketing ROI. Solving this problem is critical for improving customer satisfaction, increasing conversions, and driving long-term growth for the bank.

## 2) Answers to the 10 Business Questions 

### Business Question 1: How can we segment customers effectively based on their banking behavior and preferences?

**Data and Analysis**: We applied K-Means clustering (K=4) on customer demographics and transactional data. Key features included income, account balance, loyalty score, and transaction frequency.

**Key Insight**: Four customer segments emerged:

* High-Value Power Users – low to mid income, lower balances, high loyalty, frequent transactions.
* Value-Driven Frequent Users – low to mid income, good balances, low loyalty, low activity.
* Affluent Inactives – high income, low loyalty, infrequent transactions.
* Budget-Conscious Occasionals – high income and balances, high loyalty, low transaction volume.

**Business Impact**: This segmentation enables targeted strategies: upsell to Power Users, re-engage Affluent Inactives, build loyalty with Frequent Users, and provide incentives to Occasionals. Tailoring outreach by customer behavior improves ROI, satisfaction, and engagement.

### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns?

**Data and Analysis:** We analysed historical data on customer interactions with marketing campaigns, including email open rates, Click-Through Rates (CTR), and social media engagement. Statistical methods such as correlations and logistic regression were used to identify the strongest predictors of engagement.

**Key Insight:** Session duration, previous loyalty (poutcome), and the time since the last contact (pdays) were found to strongly correlate with customer engagement. Customers with longer session durations, a history of loyalty, and more recent interactions were more likely to engage with marketing campaigns.

**Business Impact:** To increase customer engagement, the bank should focus on strategies to encourage longer sessions, maintain customer loyalty, and ensure timely follow-ups to keep engagement levels high. This analysis also helps to identify and establish relevant Key Performance Indicators (KPIs) to track customer engagement over time, optimising resource allocation and minimising inefficiencies.


### Business Question 3: How do customer behaviours vary across different segments? 

**Data and Analysis**: We analysed customer demographics from K-Means clustering to study digital engagement, product usage, and transactions via exploratory data analysis

**Key Insight**: Cluster 0 makes more frequent, higher-value withdrawals, while Cluster 2 dominates in frequent, higher-value deposits. Across all clusters, mean product ownership is equal for buyers and non-buyers. Cluster 1 buyers show higher CTR across platforms (except Instagram for Cluster 0)

**Business Impact**: For Cluster 0, target ads during withdrawals or promote withdrawal-related products. For Cluster 1, boost CTR across social media, noting higher CTR with fewer impressions—reduce ad frequency. For Cluster 2, focus ads during deposits or highlight deposit-related products. For Cluster 3, cut ad volume on all platforms except Instagram.



### Business Question 4: What are the KPIs for assessing the success of marketing campaigns?

**Data and Analysis**: We researched online to gain insights into how the marketing funnel works. We also took reference from the various types of marketing campaigns conducted by companies and how these campaigns are typically assessed. 

**Key Insight**: Different marketing campaigns have different objectives and should be assessed accordingly. For example, the goal of an Awareness campaign is to capture the attention of people and build brand and product recognition, not necessarily to drive sales directly, as compared to a Conversion campaign where the goal is to get customers to buy a product or service. 

**Business Impact**: By breaking down marketing campaigns into 4 different types, and assessing different aspects of each of these 4 types, we can narrow down the cause behind why a campaign is unsuccessful. This reduces guesswork and allows us to more efficiently allocate our resources for marketing campaigns, reducing spending in unnecessary areas and focusing on areas which produce greater returns.



### Business Question 5: How could real-time segmentation enhance the accuracy of our marketing campaigns?

**Data and Analysis:** Building on our K-Means segmentation (K=4) from Question 1, we incorporated real-time updates to observe how customer behaviours shift dynamically. By simulating real-time updates, we identified instances where customers moved between segments due to changes in their financial activity.

**Key Insight:** This allows us to refine our customer targeting by dynamically updating segments based on the latest transactions, spending behaviour, and engagement levels. It thus prevents outdated marketing efforts, ensures that outreach remains relevant, and helps identify shifts in customer needs sooner. For instance, a Value-Driven Frequent User who begins transacting more frequently could be reclassified as a High-Value Power User, prompting a shift in marketing strategy.

**Business Impact:** Real-time segmentation ensures that marketing campaigns remain precise, timely, and responsive to customer needs, ultimately leading to improved engagement, higher conversion rates, and stronger customer relationships.


### Business Question 6: How can we predict individual customer preferences and needs for marketing purposes?

**Data and Analysis**: We utilised the UCI bank marketing data to build our customer behaviour predictive model with _ accuracy and area under precision-recall curve of _. Our model consist of an ensemble of gradient boosting models for a one vs many approach to predict whether customers will buy bank products like loans and term deposit. The important predictors  include days from last contact and month of last for all models and, job type, balance and marital status for models of specific types of bank products.

**Key Insight**: This shows that the recency of customer interactions and seasonal trends strongly influence purchasing behavior, while customer profile factors like financial stability and marital status affect preferences for specific bank products.

**Business Impact**: Thus, we suggest the bank to personalise marketing efforts according to the preferred interaction details to the preferred demographics for each bank product. This data-driven approach boosts product adoption, customer retention, and overall campaign ROI.


### Business Question 7: What strategies can we implement to optimise marketing campaigns in real-time?

**Data and Analysis**: We used data on the number of clicks and impressions for each customer to build an engagement profile. 

The algorithm is as follows: We first define an upper engagement threshold (e.g. 10% CTR). Then, when customer data is retrieved every interval, if the updated CTR of a customer exceeds the engagement threshold, we send ads featuring similar products to that customer. The higher the CTR, the more ads regarding similar products we will send.

Conversely, we define a lower engagement threshold (e.g. 2% CTR). Similarly, if the updated CTR of a customer falls below the engagement threshold, we stop sending ads regarding the previously advertised product. 

**Key Insight**: Since a high CTR on ads featuring a specific product indicates high interest, the customer will likely be interested similar products, allowing us to pinpoint personalized interest for each customer.

**Business Impact**: Tailoring our ads according to each customer's interest ensures that we maximise customer engagement, optimising customer retention.

### Business Question 8: How can we measure and maximise the ROI for personalised marketing efforts?

**Data and Analysis**: We used feature engineering methods to derive new metrics like Cost Per Click (CPC), Click-Through Rate (CTR) and various seasonality factors in the campaign metrics dataset, and the features are used in building an XGBoost model to predict our ROI. For comparison, we plotted the importance of the features, with CPC, CTR, and Campaign Type scoring the highest.

**Key Insight**: With Cost Per Click (CPC) attaining the highest importance score and by quite a considerable margin, this suggests that CPC is highly important in determining the ROI of a particular campaign. Conversely, seasonal factors like holidays and weekends generated minimal impact on ROI predictability.

**Business Impact**: Marketing campaigns should incorporate an encaptivating hook to draw more clicks on their advertisements and conduct them via affordable campaign types (e.g. social media, influencers) to boost cost-effectiveness. Timing the campaign should not matter as much, instead, aim for attractive campaigns that drive traffic on a daily basis.


### Business Question 9: How can we balance personalisation with cost-effectiveness in marketing campaigns?

**Data and Analysis**: We developed a predictive and optimisation framework using customer demographics, recent transaction history, and current economic indicators. Models predicted response probability, optimal personalisation level, and expected ROI, while a budget-constrained optimisation algorithm ensured cost-effective marketing spend.

**Key Insight**: Personalisation boosts response rates, but its cost-effectiveness varies by customer. A data-driven approach optimally allocates personalisation efforts and resources, preventing overspending on low-response customers.

**Business Impact**: Banks can maximise engagement while controlling costs by adjusting personalisation levels dynamically based on response likelihood, using optimisation algorithms to allocate budget effectively and managing customer fatigue and regulatory constraints through controlled engagement. This strategy enhances campaign ROI, customer satisfaction, and marketing efficiency, ensuring personalisation remains profitable.


### Business Question 10: How can we use machine learning to predict and mitigate customer churn?

**Data and Analysis:** The first model used a banking customer churn dataset with actual labels, prioritising recall due to the high churn costs. Age and number of products are key predictors. The second model, trained on the UCI Credit Card dataset, required assumed churn definitions. Customer churns if they:

1. Have had no payments for the last two months
2. Have decreased card usage over the past three months
3. Make large, sudden payments to settle their debt.

Bill amounts were the strongest predictors. Lacking labels, we balanced recall and F1. Both models use Random Forest.

**Key Insight:** Older customers and those with fewer products are more likely to churn, requiring targeted retention efforts. Customers with higher outstanding credit balances are also more likely to churn.

**Business Impact:** To reduce churn, the bank should focus on older customers, single-product users, and those with high outstanding balances, providing personalised support and incentives.


## 3) Insights and Business Impact
By proactively identifying customers at risk of churning, the bank can implement personalised retention strategies. This approach not only helps minimise customer attrition but also lowers acquisition costs. Enhancing customer satisfaction through tailored engagement also strengthens loyalty, boosts lifetime value, and builds a sustainable competitive advantage.

When it comes to evaluating whether or not a marketing campaign was successful, it is important to keep in mind the objective of the marketing campaign. Different marketing campaigns have different goals, whether it be improving brand recognition and visibility or getting customers to buy a product. As such, we should not use a one-size-fits-all approach but rather adapt our evaluation KPIs accordingly. By doing so, we can pinpoint areas of weaknesses with our marketing strategies, and be able to more efficiently utilise the resources allocated towards marketing, ultimately helping the bank to cut unnecessary costs and increase ROI and profitability.


## 4) Recommendations
We can start by developing predictive models to segment customers based on behaviour and risk factors, enabling early identification of high-risk customers. Once identified, we can apply personalised retention strategies such as targeted promotions, exclusive offers, and tailored customer support. This approach aims to enhance customer loyalty, reduce churn, and improve long-term engagement and value for the bank.

We can also leverage the key performance indicators (KPIs) identified to better track and measure marketing success. By continuously monitoring these indicators, the bank can adjust its strategies in real time, ensuring they remain aligned with customer needs and preferences. Additionally, continuous KPI analysis will help identify underperforming areas, enabling the bank to reallocate marketing resources more efficiently and maximise the overall impact of its campaigns, ultimately leading to improved customer satisfaction and higher ROI.



## 5) Conclusion and Next Steps

By leveraging AI-driven personalised marketing, the bank can enhance customer retention, improve engagement, and optimise marketing spend. Identifying at-risk customers early and tailoring retention strategies boosts loyalty and profitability, while refining KPIs ensures more effective campaign evaluations and resource allocation.

Moving forward, integrating real-time predictive models will enable proactive engagement by responding to customer behaviour as they happen. Additionally, conducting rigorous impact assessments of personalised campaigns will provide data-driven validation of their effectiveness, ensuring continuous optimisation. Developing a cost-effective AI model that balances performance with scalability will be essential for long-term success. By continuously refining strategies based on real-time data, customer feedback, and performance metrics, the bank can drive higher customer satisfaction, maximise return on investment, and maintain a strong competitive edge in the evolving financial landscape.



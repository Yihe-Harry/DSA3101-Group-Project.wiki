# DSA3101 Group 13 Project Wiki


## 1) Project Overview

**Objective:**
This project aims to develop an Artificial Intelligence (AI)-driven system using Machine Learning (ML) techniques to create personalised marketing campaigns for a bank. By leveraging customer data, the system seeks to enhance engagement, boost conversion rates, and optimise marketing resource allocation, improving the bank’s overall marketing Return on Investment (ROI).

**Problem Statement:**
The bank’s marketing efforts are inefficient due to the underutilisation of customer data. These strategies fail to effectively engage customers, resulting in suboptimal engagement and conversions. Hence, this project aims to utilise the large amounts of data available to segment customers, predict their needs, and personalize marketing campaigns to enhance engagement.

**Industry Context:**
In today's competitive banking industry, personalised marketing is essential for customer retention and acquisition. Customers are now expecting banks to develop personalised banking experience for them. Hence, banks must move beyond traditional, one-size-fits-all strategies to data-driven approaches that cater to individual customer preferences. Properly leveraging customer data is crucial for staying competitive and ensuring sustained growth in a crowded market.

**Why It’s a Problem:**
Ineffective marketing strategies lead to wasted resources, lower engagement, and missed opportunities. By not using customer data effectively, the bank is failing to target the right people with the right messages, which directly impacts marketing ROI. Solving this problem is critical for improving customer satisfaction, increasing conversions, and driving long-term growth for the bank.

## 2) Answers to the 10 Business Questions 

### Business Question 1: How can we segment customers effectively based on their banking behavior and preferences? 

**Data and Analysis**: We used customer demographic and transactional data to build a segmentation model using K-Means clustering. Features such as income, account balance, loyalty score, and transaction frequency were key inputs. Customers were grouped based on similarities in their banking behavior and preferences.

**Key Insight**: Our analysis revealed five distinct customer segments. For example:

High-Value Power Users and Value-Driven Frequent Users were highly active but differed in loyalty and income.
Affluent Inactives had high income and balances but low engagement.
Cautious Regulars showed strong loyalty despite moderate transaction volume.
Budget-Conscious Occasionals had lower loyalty and infrequent activity.
Notably, transaction behavior, loyalty score, and account activity were stronger indicators of customer type than income or age alone.

**Business Impact**: This segmentation enables targeted marketing strategies:

Prioritize upselling and product bundling to High-Value Power Users.
Design re-engagement campaigns for Affluent Inactives.
Offer loyalty incentives to retain Cautious Regulars.
Create budget-friendly offerings for Budget-Conscious Occasionals.
By tailoring marketing strategies to each segment’s behavior, the bank can drive higher campaign ROI, boost product uptake, and improve customer satisfaction.

### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns?

**Data and Analysis:** We analyzed historical data on customer interactions with marketing campaigns, including email open rates, click-through rates, and social media engagement. Statistical methods such as correlations and logistic regression were used to identify the strongest predictors of engagement.

**Key Insight:** Session duration, previous loyalty (poutcome), and the time since the last contact (pdays) were found to strongly correlate with customer engagement. Customers who had longer session durations, a history of loyalty, and more recent interactions were more likely to engage with marketing campaigns.

**Business Impact:** To increase customer engagement, the business should focus on strategies to encourage longer sessions, maintain customer loyalty, and ensure timely follow-ups to keep engagement levels high. This analysis also helps to identify and establish relevant key performance indicators (KPIs) to track customer engagement over time, optimizing resource allocation and minimizing inefficiencies.


### Business Question 3: How do customer behaviors vary across different segments? 

**Data and Analysis**: We analyzed customer demographics from k-means clustering to study digital engagement, product usage, and transactions via exploratory data analysis

**Key Insight**: Cluster 0 makes more frequent, higher-value withdrawals, while Cluster 2 dominates in frequent, higher-value deposits. Across all clusters, mean product ownership is equal for buyers and non-buyers. Cluster 1 buyers show higher CTR across platforms (except Instagram for Cluster 0)

**Business Impact**: For Cluster 0, target ads during withdrawals or promote withdrawal-related products. For Cluster 1, boost CTR across social media, noting higher CTR with fewer impressions—reduce ad frequency. For Cluster 2, focus ads during deposits or highlight deposit-related products. For Cluster 3, cut ad volume on all platforms except Instagram.



### Business Question 4: What are the key performance indicators (KPIs) for assessing the success of marketing campaigns?

**Data and Analysis**: We researched online to gain insights on how the typical marketing funnel works. We also took reference from the various type of marketing campaigns conducted by companies and how these campaigns are typically assessed. It turns out that customers go through a process known as the customer life cycle whenever they buy a product or service, and marketing funnels detail each step in this process.

**Key Insight**: Not all marketing campaigns should be assessed in the same way, as different marketing campaigns have different objectives. For example, the goal of an Awareness campaign is to capture the attention of people and build brand and product recognition, not necessarily to drive sales directly, as compared to a Conversion campaign where the goal is to get customers to buy a product or service. These campaigns, while related, serve different functions and are targeted at different audiences, thus should be evaluated differently.

Awareness - Reach can be assessed with traffic metrics such as impressions and website traffic, while brand and product recognition could be assessed by branded search volume as well as social media mentions
Consideration - Customer engagement can be measured by click thru rate, website engagement and conversion rate, while ROI can be measured via cost per lead
Conversion - Conversion rate should be weighed against cost metrics such as Customer acquisition cost and cost per acquisition to achieve a balance, such that a high level of conversions are obtained without having to overspend
Loyalty - Customer retention rate, Churn rate and customer satisfaction are useful KPIs to gauge customer loyalty. Customer lifetime value and Repeat purchase rate are effective cost metrics to look at which can affect spending on other campaign types

**Business Impact**: By breaking down marketing campaigns into the 4 different types, and assessing different aspects of each of these 4 types, we can narrow down the cause behind why a campaign is unsuccessful. This reduces guesswork and allow us to more efficiently allocate our resources for marketing campaigns. We reduce spending in unnecessary areas and direct our spending towards areas which produce greater returns.



### Business Question 5: How could real-time segmentation enhance the accuracy of our marketing campaigns?

**Data and Analysis:** We used the data and model from Question 1 to understand how customer segmentation can lead to more personalised marketing campaigns, making outreach more targeted and intentional. We stimulated real-time updates in the segmentation process and observed that some customers were reclassified into a different segment.

**Key Insight:** By stimulating real-time segmentation, we are able to avoid outdated targeting, missed opportunities, and inefficient marketing efforts. Real-time segmentation dynamically updates customer groups based on their latest behaviour, transactions, and interactions. This allows banks to quickly recognise shifts in customer needs and preferences, which makes their marketing efforts more precise and effective.

**Business Impact:** For example, if a customer had a significant pay increment and started making higher monetary transactions, they can be moved to a "High-Value Customer" segment. As a result, the bank can immediately offer them exclusive credit card perks or investment opportunities, rather than generic promotions that might not be relevant anymore. By delivering more timely and personalised offers, banks can improve customer engagement, satisfaction, and conversion rates.


### Business Question 6: How can we predict individual customer preferences and needs for marketing purposes?

**Data and Analysis**: We utilised the UCI bank marketing data to build our customer behaviour predictive model with _ accuracy and f1 score of _. Our model consist of an ensemble of gradient boosting models for a one vs many approach to predict whether customers will buy bank products like loans and term deposit. ___ are important predictors. 

**Key Insight**: This shows that...

**Business Impact**: 


### Business Question 7: What strategies can we implement to optimize marketing campaigns in real-time?

**Data and Analysis**: We used data on the number of clicks and impressions for each customer to build an engagement profile. 

The algorithm is as follows: We first define an upper engagement threshold (e.g. 10% CTR (click through rate)). Then, when customer data is retrieved every interval, if the updated CTR of a customer exceeds the engagement threshold, we send an ad which features a similar product to that customer on the platform that he/she uses the most, determined by the number of impressions on each platform. The higher the CTR, the more ads regarding similar products we will send.

Conversely, we define a lower engagement threshold (e.g. 2% CTR). Similarly, when customer data is retrieved every interval, if the updated CTR of a customer falls below the engagement threshold, we stop sending ads regarding the previously advertised product. 

**Key Insight**: Since a high CTR on ads featuring a specific product indicates high interest, it is reasonable to assume that the customer will like similar products.

**Business Impact**: This ensures that we maximize customer engagement, optimizing customer retention.


### Business Question 8: How can we measure and maximize the return on investment (ROI) for personalized marketing efforts?

**Data and Analysis**: We first defined the ROI metric based on the Customer Lifetime Value (CLV) for each customer, and then predicted the ROI for the marketing campaign for each of the three channels: Facebook, Twitter and Instagram, using models like Logistic Regression and Decision Tree to predict the ROI for each channel.

**Key Insight**: Advertising the marketing campaign through Instagram yielded the largest ROI. It was also found that customers with higher income were more likely to yield a higher CLV and in turn, ROI, suggesting that monthly income is a strong positive predictor of ROI.

**Business Impact**: Allocating more resources to advertise on Instagram compared to other platforms, and targeting our ads towards high-income individuals by providing personalized attention to their needs, are integral to increasing marketing efficiency.


### Business Question 9: How can we balance personalization with cost-effectiveness in marketing campaigns?

**Data and Analysis**: We developed a predictive and optimisation framework using customer demographics, recent transaction history, and current economic indicators. Models predicted response probability, optimal personalisation level, and expected ROI, while a budget-constrained optimisation algorithm ensured cost-effective marketing spend.

**Key Insight**: Personalisation boosts response rates, but its cost-effectiveness varies by customer. A data-driven approach optimally allocates personalisation efforts and resources, preventing overspending on low-response customers.

**Business Impact**: Banks can maximise engagement while controlling costs by adjusting personalisation levels dynamically based on response likelihood, using optimisation algorithms to allocate budget effectively and managing customer fatigue and regulatory constraints through controlled engagement. This strategy enhances campaign ROI, customer satisfaction, and marketing efficiency, ensuring personalisation remains profitable.


### Business Question 10: How can we use machine learning to predict and mitigate customer churn?
**Data and Analysis:** The first model used a banking customer churn dataset with actual labels, prioritising recall due to the high churn costs. Age and number of products are key predictors. The second model, trained on the UCI Credit Card dataset, required assumed churn definitions. Customer churns if they:

- Have had no payments for the last two months
- Have decreased card usage over the past three months
- Make large, sudden payments to settle their debt.

Bill amounts were the strongest predictors. Lacking labels, we balanced recall and F1. Both models use Random Forest.

**Key Insight:** Older customers and those with fewer products are more likely to churn, requiring targeted retention efforts. Customers with higher outstanding credit balances are also more likely to churn.

**Business Impact:** To reduce churn, the bank should focus on older customers, single-product users, and those with high outstanding balances, providing personalised support and incentives.


## 3) Insights and Business Impact
By proactively identifying customers at risk of churning, the bank can implement personalised retention strategies. This approach not only helps minimise customer attrition but also lowers acquisition costs. Enhancing customer satisfaction through tailored engagement also strengthens loyalty, boosts lifetime value, and builds a sustainable competitive advantage.
When it comes to evaluating whether or not a marketing campaign was successful, it is important to keep in mind the objective of the marketing campaign. Different marketing campaigns have different goals, whether it be improving brand recognition and visibility or getting customers to buy a product. As such, we should not use a one-size-fits-all approach, but rather adapt our evaluation KPIs accordingly. By doing so, we are able to pinpoint areas of weaknesses with our marketing strategies, and be able to more efficiently utilise the resources allocated towards marketing, ultimately helping the bank to cut unnecessary costs and increase ROI and profitability.


## 4) Recommendations
We can start by developing predictive models to segment customers based on behavior and risk factors, enabling early identification of high-risk customers. Once identified, we can apply personalised retention strategies such as targeted promotions, exclusive offers, and tailored customer support. This approach aims to enhance customer loyalty, reduce churn, and improve long-term engagement and value for the bank. <br>

We can also leverage the key performance indicators (KPIs) identified to better track and measure marketing success. By continuously monitoring these indicators, the bank can adjust its strategies in real-time, ensuring they remain aligned with customer needs and preferences.
Additionally, continuous KPI analysis will help identify underperforming areas, enabling the bank to reallocate marketing resources more efficiently and maximise the overall impact of its campaigns, ultimately leading to improved customer satisfaction and higher ROI.



## 5) Conclusion and Next Steps



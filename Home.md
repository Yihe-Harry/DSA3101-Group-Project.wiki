# DSA3101 Group 13 Project Wiki

## 1) Project Overview (224)

**Objective:**
This project aims to develop an Artificial Intelligence (AI)-driven system using Machine Learning (ML) techniques to create personalised marketing campaigns for a bank. By leveraging customer data, the system seeks to enhance engagement, boost conversion rates, and optimise marketing resource allocation, improving the bank’s overall marketing Return on Investment (ROI).

**Problem Statement:**
The bank’s marketing efforts are inefficient due to the underutilisation of customer data. Traditional marketing methods lack the personalisation aspect and behaviour prediction capabilities. Such strategies fail to effectively engage customers, resulting in suboptimal engagement and conversions. Hence, this project aims to utilise the large amounts of data available to segment customers, predict their needs, and personalise marketing campaigns to enhance engagement.

**Industry Context:**
Personalised marketing is essential for customer retention and acquisition in today's competitive banking industry. Customers are now expecting banks to develop personalised banking experience for them. Hence, banks must move beyond traditional generic strategies to data-driven approaches that cater to individual customer preferences. Properly leveraging customer data is crucial for staying competitive and ensuring sustained growth in this crowded market.

**Why It’s a Problem:**
Ineffective marketing strategies lead to wasted resources, lower engagement, hence missed opportunities. By not using customer data effectively, the bank fails to target the right people with the right messages, which impacts marketing ROI. Solving this problem is critical for building strong customer relations, increasing conversions, and driving sustainable, long-term growth for the bank.



## 2) Answers to the 10 Business Questions 

### Business Question 1: How can we segment customers effectively based on their banking behaviour and preferences? (136)

**Data and Analysis**: We applied K-Means clustering (K=4) on customer demographics and transactional data. Key features included income, account balance, loyalty score, and transaction frequency.

**Key Insight**: Four customer segments emerged:

* Cluster 0: High-Value Power Users – low to mid-income, lower balances, high loyalty, frequent transactions.
* Cluster 1: Value-Driven Frequent Users – low to mid-income, good balances, low loyalty, low activity.
* Cluster 2: Affluent Inactives – high income, low loyalty, infrequent transactions.
* Cluster 3: Budget-Conscious Occasionals – high income and balances, high loyalty, low transaction volume.

**Business Impact**: This segmentation enables targeted strategies: upsell to Power Users, re-engage Affluent Inactives, build loyalty with Frequent Users, and provide incentives to Occasionals. Tailoring outreach by customer behaviour improves ROI, satisfaction, and engagement.



### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns? (139)

**Data and Analysis:** We analysed historical data on customer interactions with marketing campaigns, including email open rates, Click-Through Rates (CTR), and social media engagement. Statistical methods such as correlations and logistic regression were used to identify the strongest predictors of engagement.

**Key Insight:** Session duration, loyalty score, and the time since the last contact were strongly correlated with customer engagement. Customers with longer session durations, a history of loyalty, and more recent interactions were more likely to engage with marketing campaigns.

**Business Impact:** To increase customer engagement, the bank should focus on strategies to encourage longer sessions, maintain customer loyalty, and ensure timely follow-ups to keep engagement levels high. This analysis also helps to identify and establish relevant Key Performance Indicators (KPIs) to track customer engagement over time, optimising resource allocation and minimising inefficiencies.



### Business Question 3: How do customer behaviours vary across different segments? (127)

**Data and Analysis**: We analysed customer demographics from Question 1 to study digital engagement, product usage, and transactions via exploratory data analysis

**Key Insight**: Cluster 0 makes more frequent higher-value withdrawals, while Cluster 2 dominates in frequent, higher-value deposits. Across all clusters, mean product ownership is equal for buyers and non-buyers. Cluster 1 buyers show higher CTR across platforms (except Instagram for Cluster 0)

**Business Impact**: For Cluster 0, target ads during withdrawals or promote withdrawal-related products. For Cluster 1, boost CTR across social media, noting higher CTR with fewer impressions—reduce ad frequency. For Cluster 2, focus ads during deposits or highlight deposit-related products. For Cluster 3, cut ad volume on all platforms except Instagram.



### Business Question 4: What are the KPIs for assessing the success of marketing campaigns? (140)

**Data and Analysis**: We conducted researched to understand marketing funneling, taking reference from the various types of marketing campaigns conducted by companies and how these campaigns are typically assessed. 

**Key Insight**: Different marketing campaigns have different objectives and should be assessed accordingly. For example, an awareness campaign is to capture people's attention and build brand and product recognition, not necessarily to drive sales directly, compared to a conversion campaign which focuses on getting customers to buy a product or service. 

**Business Impact**: By breaking down marketing campaigns into 4 different types, and assessing different aspects of each type, we can narrow down the cause of a campaign's failure. This reduces guesswork and allows us to efficiently allocate our resources for marketing campaigns, reducing spending in unnecessary areas and focusing on areas which produce greater returns.



### Business Question 5: How could real-time segmentation enhance the accuracy of our marketing campaigns? (147)

**Data and Analysis:** Building on our model from Question 1, we incorporated real-time updates to observe how customer behaviour shift dynamically. By simulating real-time updates, we identified instances where customers moved between segments due to changes in their financial activity.

**Key Insight:** This refines our customer targeting by dynamically updating segments based on latest transactions, spending behaviour, and engagement levels. Thus, marketing data remains updated and relevant, and identifies early shifts in customer demand. For instance, a Value-Driven Frequent User who begins transacting more frequently could be reclassified as a High-Value Power User, prompting a change in marketing strategy.

**Business Impact:** Real-time segmentation ensures that marketing campaigns remain responsive to customer needs, boosting conversion rates and customer relationships. Bank marketers need to closely monitor each customer segment, and predict how bank products or real-life events influence customers behave or move between segments.



### Business Question 6: How can we predict individual customer preferences and needs for marketing purposes? (140)

**Data and Analysis**: We utilised the UCI bank marketing data to build our customer behaviour predictive model. Our model consists of an ensemble of gradient boosting models for a one vs many approach to predict whether customers will buy bank products like loans and term deposits. Important features included days from the last contact, while features like employment and marital status were specific for different bank products' models.

**Key Insight**: This shows that the recency of customer interactions and seasonal trends strongly influence purchasing behaviour, while customer profile factors like financial stability and marital status affect preferences for specific bank products.

**Business Impact**: The bank can tailor its marketing strategies based on customers' preferred communication methods and demographic profiles for each bank product. This data-driven approach boosts product adoption, customer retention, and overall campaign ROI.



### Business Question 7: What strategies can we implement to optimise marketing campaigns in real-time? (129)

**Data and Analysis**: We built a dynamic engagement profile by tracking customer clicks and impressions. Using a threshold-based approach, we optimised ad delivery—customers with higher CTR receiving more ads for similar products on their most-used platform while low CTR saw ads discontinued. By updating engagement data regularly, marketing efforts remained responsive and personalised.

**Key Insight**: CTR is a strong indicator of customer interest. By analysing engagement levels, we can predict preferences and tailor ad recommendations, improving marketing relevance.

**Business Impact**: This strategy keeps marketing campaigns dynamic and customer-focused. By adjusting ad frequency and content in real-time, the bank enhances customer experience, boosts engagement, and improves retention, leading to greater marketing efficiency and higher ROI.



### Business Question 8: How can we measure and maximise the ROI for personalised marketing efforts? (138)

**Data and Analysis**: We used feature engineering to derive new metrics and various seasonality factors in the campaign metrics dataset to build a XGBoost model for ROI prediction. For comparison, we plotted the importance of the features, with Cost Per Click (CPC) scoring the highest.

**Key Insight**: With CPC attaining the highest importance score and by quite a considerable margin, this suggests that CPC is highly important in determining the ROI of a particular campaign. Conversely, seasonal factors like holidays and weekends generated minimal impact on ROI predictability.

**Business Impact**: Marketing campaigns should incorporate hooks (e.g. highlighting rewarding cashback programmes for cards) to draw clicks and be conducted via affordable campaign types (e.g. email, influencers). Seasonality is unimportant, hence, bank marketing teams should aim for attractive campaigns that can drive traffic daily.

### Business Question 9: How can we balance personalisation with cost-effectiveness in marketing campaigns? (125)

**Data and Analysis**: We developed a predictive and optimisation framework using customer demographics, recent transaction history, and current economic indicators. Models predicted response probability, optimal personalisation level and expected ROI. A budget-constrained optimisation algorithm ensured cost-effective marketing spend.

**Key Insight**: Personalisation boosts response rates, but cost-effectiveness varies by customer. A data-driven approach optimally allocates personalisation efforts and resources, preventing overspending on low-response customers.

**Business Impact**: Banks can maximise engagement while controlling costs by adjusting personalisation levels dynamically based on response likelihood, using optimisation algorithms to allocate budget effectively and managing customer fatigue and regulatory constraints through controlled engagement. This strategy enhances campaign ROI, customer satisfaction, and marketing efficiency, ensuring personalisation remains profitable.



### Business Question 10: How can we use machine learning to predict and mitigate customer churn? (163)

**Data and Analysis:** The first model used a banking customer churn dataset with actual labels, prioritising recall due to the high churn costs. Age and number of products are key predictors. The second model, trained on the UCI Credit Card dataset, required assumed churn definitions. Customer churns if they:

* Have no payments for the last two months
* Have decreased card usage over the past three months
* Make large, sudden payments to settle their debt.

Bill amounts were the strongest predictors. Lacking labels, we balanced recall and F1. Both models use Random Forest.

**Key Insight:** Older customers and those with fewer products are more likely to churn, requiring targeted retention efforts. Customers with higher outstanding credit balances are also more likely to churn.

**Business Impact:** To reduce churn, the bank should focus on key customer segments: engaging older customers with tailored support, encouraging single-product users to adopt more services, and assisting high-balance customers with debt management. By doing so, the bank can enhance customer loyalty, increase retention, and drive long-term profitability.


## 3) Insights and Business Impact (137)
By proactively identifying customers at risk of churning, the bank can implement personalised retention strategies. This approach not only helps minimise customer attrition but also lowers acquisition costs. Enhancing customer satisfaction through tailored engagement strengthens loyalty, boosts lifetime value, and builds a sustainable competitive advantage.

When evaluating a marketing campaign's success, it is important to keep in mind the objective of the marketing campaign. Different marketing campaigns have different goals, such as improving brand recognition and awareness or getting customers to buy a product. As such, we should avoid a one-size-fits-all approach but rather adapt our evaluation KPIs accordingly. By doing so, we can pinpoint areas of improvement with our marketing strategies, and be able to more efficiently utilise the resources allocated towards marketing, ultimately helping the bank cut unnecessary costs and increase ROI and profitability.


## 4) Recommendations (128)
We can start with developing predictive models to segment customers based on behaviour and risk factors, enabling early identification of high-risk customers. Once identified, we can apply targeted retention strategies such as personalised promotions, exclusive offers, and tailored customer support. This approach aims to enhance customer loyalty, reduce churn, and improve long-term engagement and value for the bank.

We can also leverage the KPIs identified to track and measure marketing success. By continuously monitoring these indicators, the bank can adjust its strategies in real-time, ensuring they remain aligned with customer needs and preferences. Additionally, continuous analysis will help identify underperforming areas, enabling the bank to reallocate marketing resources more efficiently and maximise the overall impact of its campaigns, ultimately leading to improved customer satisfaction and higher ROI.



## 5) Conclusion and Next Steps (143)

By leveraging AI-driven personalised marketing, the bank can enhance customer retention, improve engagement, and optimise marketing spend. Identifying at-risk customers early and tailoring retention strategies boosts loyalty and profitability while refining KPIs ensures more effective campaign evaluations and resource allocation.

Moving forward, integrating real-time predictive models will enable proactive engagement by responding to customer behaviour as they happen. Banks should explore new database infrastructures or cloud solutions to maintain real-time data streams. This would be crucial for the training of future prediction models. Additionally, conducting rigorous impact assessments of personalised campaigns will provide data-driven validation of their effectiveness, ensuring continuous optimisation. Developing a cost-effective AI model that balances performance with scalability will be essential for long-term success. By continuously refining strategies based on real-time data, the bank can retain their customer base and maintain a strong competitive edge in the evolving financial landscape.



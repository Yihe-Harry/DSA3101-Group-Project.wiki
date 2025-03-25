## Answers to the 10 Business Questions 

### Business Question 1: How can we segment customers effectively based on their banking behaviour and preferences?

**Data and Analysis**: We applied K-Means clustering (K=4) on customer demographics and transactional data. Key features included income, account balance, loyalty score, and transaction frequency.

**Key Insight**: Four customer segments emerged:

* Cluster 0: High-Value Power Users – low to mid-income, lower balances, high loyalty, frequent transactions.
* Cluster 1: Value-Driven Frequent Users – low to mid-income, good balances, low loyalty, low activity.
* Cluster 2: Affluent Inactives – high income, low loyalty, infrequent transactions.
* Cluster 3: Budget-Conscious Occasionals – high income and balances, high loyalty, low transaction volume.

**Business Impact**: This segmentation enables targeted strategies: upsell to Power Users, re-engage Affluent Inactives, build loyalty with Frequent Users, and provide incentives to Occasionals. Tailoring outreach by customer behaviour improves ROI, satisfaction, and engagement.



### Business Question 2: What factors are most strongly correlated with customer engagement in marketing campaigns?

**Data and Analysis:** We analysed historical data on customer interactions with marketing campaigns, including email open rates, Click-Through Rates (CTR), and social media engagement. Statistical methods such as correlations and logistic regression were used to identify the strongest predictors of engagement.

**Key Insight:** Session duration, loyalty score, and the time since the last contact were strongly correlated with customer engagement. Customers with longer session durations, a history of loyalty, and more recent interactions were more likely to engage with marketing campaigns.

**Business Impact:** To increase customer engagement, the bank should focus on strategies to encourage longer sessions, maintain customer loyalty, and ensure timely follow-ups to keep engagement levels high. This analysis also helps to identify and establish relevant Key Performance Indicators (KPIs) to track customer engagement over time, optimising resource allocation and minimising inefficiencies.



### Business Question 3: How do customer behaviours vary across different segments?

**Data and Analysis**: We analysed customer demographics from Question 1 to study digital engagement, product usage, and transactions via exploratory data analysis

**Key Insight**: Cluster 0 makes more frequent higher-value withdrawals, while Cluster 2 dominates in frequent, higher-value deposits. Across all clusters, mean product ownership is equal for buyers and non-buyers. Cluster 1 buyers show higher CTR across platforms (except Instagram for Cluster 0)

**Business Impact**: Understanding behavioural differences across segments enables the bank to tailor product offerings and marketing strategies more effectively. Additionally, recognising platform-specific engagement patterns allows for more targeted digital marketing, optimising ad placements to drive higher conversion rates. This data-driven approach enhances customer satisfaction, improves marketing efficiency, and maximises product adoption.



### Business Question 4: What are the KPIs for assessing the success of marketing campaigns? 

**Data and Analysis**: We conducted researched to understand marketing funneling, taking reference from the various types of marketing campaigns conducted by companies and how these campaigns are typically assessed. 

**Key Insight**: Different marketing campaigns have different objectives and should be assessed accordingly. For example, an awareness campaign is to capture people's attention and build brand and product recognition, not necessarily to drive sales directly, compared to a conversion campaign which focuses on getting customers to buy a product or service. 

**Business Impact**: By breaking down marketing campaigns into 4 different types, and assessing different aspects of each type, we can narrow down the cause of a campaign's failure. This reduces guesswork and allows us to efficiently allocate our resources for marketing campaigns, reducing spending in unnecessary areas and focusing on areas which produce greater returns.



### Business Question 5: How could real-time segmentation enhance the accuracy of our marketing campaigns? 

**Data and Analysis:** Building on our model from Question 1, we incorporated real-time updates to observe how customer behaviour shift dynamically. By simulating real-time updates, we identified instances where customers moved between segments due to changes in their financial activity.

**Key Insight:** This refines our customer targeting by dynamically updating segments based on latest transactions, spending behaviour, and engagement levels. Thus, marketing data remains updated and relevant, and identifies early shifts in customer demand. For instance, a Value-Driven Frequent User who begins transacting more frequently could be reclassified as a High-Value Power User, prompting a change in marketing strategy.

**Business Impact:** Real-time segmentation ensures that marketing campaigns remain responsive to customer needs, boosting conversion rates and customer relationships. Bank marketers need to closely monitor each customer segment, and predict how bank products or real-life events influence customers behave or move between segments.



### Business Question 6: How can we predict individual customer preferences and needs for marketing purposes? 

**Data and Analysis**: We utilised the UCI bank marketing data to build our customer behaviour predictive model. Our model consists of an ensemble of gradient boosting models for a one vs many approach to predict whether customers will buy bank products like loans and term deposits. Important features included days from the last contact, while features like employment and marital status were specific for different bank products' models.

**Key Insight**: This shows that the recency of customer interactions and seasonal trends strongly influence purchasing behaviour, while customer profile factors like financial stability and marital status affect preferences for specific bank products.

**Business Impact**: The bank can tailor its marketing strategies based on customers' preferred communication methods and demographic profiles for each bank product. This data-driven approach boosts product adoption, customer retention, and overall campaign ROI.



### Business Question 7: What strategies can we implement to optimise marketing campaigns in real-time?

**Data and Analysis**: We built a dynamic engagement profile by tracking customer clicks and impressions. Using a threshold-based approach, we optimised ad delivery—customers with higher CTR receiving more ads for similar products on their most-used platform while low CTR saw ads discontinued. By updating engagement data regularly, marketing efforts remained responsive and personalised.

**Key Insight**: CTR is a strong indicator of customer interest. By analysing engagement levels, we can predict preferences and tailor ad recommendations, improving marketing relevance.

**Business Impact**: This strategy keeps marketing campaigns dynamic and customer-focused. By adjusting ad frequency and content in real-time, the bank enhances customer experience, boosts engagement, and improves retention, leading to greater marketing efficiency and higher ROI.



### Business Question 8: How can we measure and maximise the ROI for personalised marketing efforts?

**Data and Analysis**: We used feature engineering to derive new metrics and various seasonality factors in the campaign metrics dataset to build a XGBoost model for ROI prediction. For comparison, we plotted the importance of the features, with Cost Per Click (CPC) scoring the highest.

**Key Insight**: With CPC attaining the highest importance score and by quite a considerable margin, this suggests that CPC is highly important in determining the ROI of a particular campaign. Conversely, seasonal factors like holidays and weekends generated minimal impact on ROI predictability.

**Business Impact**: Marketing campaigns should incorporate hooks (e.g. highlighting rewarding cashback programmes for cards) to draw clicks and be conducted via affordable campaign types (e.g. email, influencers). Seasonality is unimportant, hence, bank marketing teams should aim for attractive campaigns that drive consistent traffic daily.



### Business Question 9: How can we balance personalisation with cost-effectiveness in marketing campaigns?

**Data and Analysis**: We developed a predictive and optimisation framework using customer demographics, recent transaction history, and current economic indicators. Models predicted response probability, optimal personalisation level and expected ROI. A budget-constrained optimisation algorithm ensured cost-effective marketing spend.

**Key Insight**: Personalisation boosts response rates, but cost-effectiveness varies by customer. A data-driven approach optimally allocates personalisation efforts and resources, preventing overspending on low-response customers.

**Business Impact**: Banks can maximise engagement while controlling costs by adjusting personalisation levels dynamically based on response likelihood, using optimisation algorithms to allocate budget effectively and managing customer fatigue and regulatory constraints through controlled engagement. This strategy enhances campaign ROI, customer satisfaction, and marketing efficiency, ensuring personalisation remains profitable.



### Business Question 10: How can we use machine learning to predict and mitigate customer churn? 

**Data and Analysis:** The first model used a banking customer churn dataset with actual labels, prioritising recall due to the high churn costs. Age and number of products are key predictors. The second model, trained on the UCI Credit Card dataset, required assumed churn definitions:

* No payments for two months
* Decreased card usage over three months
* Large, sudden debt payments

Bill amounts were the strongest predictors. Lacking labels, we balanced recall and F1. Both models use Random Forest.

**Key Insight:** Older customers and those with fewer products are more likely to churn, requiring targeted retention efforts. Customers with higher outstanding credit balances are also more likely to churn.

**Business Impact:** To reduce churn, the bank should focus on key customer segments: engaging older customers with tailored support, encouraging single-product users to adopt more services, and assisting high-balance customers with debt management. By doing so, the bank can enhance customer loyalty, increase retention, and drive long-term profitability.
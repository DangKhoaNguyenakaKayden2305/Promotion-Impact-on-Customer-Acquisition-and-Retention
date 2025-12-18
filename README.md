**Promotion Impact & Customer Retention Analysis**

(Capstone Project – SCQA Structured Report)

**Situation**

Promotions are widely used by businesses to stimulate short-term sales and attract new customers. In the ticket-based sales model analysed in this project, promotional campaigns represent a significant portion of total transactions. From a business perspective, promotions are commonly assumed to be effective tools for customer acquisition and revenue growth.

The dataset used in this project contains transaction-level ticket data, including customer identifiers, transaction time, ticket type (promotion or non-promotion), and purchase sequence. This allows for an in-depth analysis of customer behaviour over time, rather than focusing solely on aggregated sales figures.
<img width="655" height="394" alt="image" src="https://github.com/user-attachments/assets/4c2b9614-66b9-4552-9fcd-eb3db83e1fe5" />

==> 63% ticket sale drived from promotion. 
**Complication**

While promotions clearly increase transaction volume, their long-term business value is uncertain. High promotional sales do not necessarily indicate strong customer loyalty or sustainable growth. There is a risk that promotions mainly attract price-sensitive customers who make a single purchase and do not return.

From a strategic perspective, relying heavily on promotions without understanding customer retention may lead to inflated short-term performance metrics while masking weak long-term customer value. Therefore, the key challenge is not measuring sales volume, but understanding how customers behave after their first interaction with the business.
<img width="1618" height="727" alt="image" src="https://github.com/user-attachments/assets/ee54bbbd-a4de-4b44-966f-80f112f63e69" />
==> While promotions boost short-term volume, sales patterns appear volatile, raising concerns about sustainability and customer loyalty

**Question**

This project aims to address the following key business questions:

1. What proportion of total ticket sales is driven by promotions?

2. How do customers who enter through promotions behave over time?

3. Is customer retention different between:

Customers whose first purchase is a promotion, and

Customers whose first purchase is non-promotional?

By answering these questions, the analysis seeks to evaluate whether promotions contribute to sustainable customer relationships or primarily generate one-off transactions.

**Answer (Analysis & Insights)**
**Data Preparation & Methodology**

The analysis uses transaction-level data filtered to completed transactions (status_id = 1) after January 2022. Customers are ranked by purchase order using a cumulative count (row_number) to identify each customer’s first, second, and subsequent purchases.

Customers are then segmented into cohorts based on their first purchase type:

Promotion-first customers

Non-promotion-first customers

Retention is measured by identifying whether customers return for a second purchase.
<img width="878" height="548" alt="image" src="https://github.com/user-attachments/assets/51994097-bc75-4a11-868a-4c833e90d19f" />
==> This analysis shows that promotions are predominantly one-off, discount-driven interactions, which helps explain the weaker retention observed among promotion-first customers.
<img width="1121" height="785" alt="image" src="https://github.com/user-attachments/assets/1d48f3b1-376c-4ce4-9113-6c9d5857a3b6" />
==> 1. Retention drops sharply after first purchase
    2. Retention is consistently low across cohorts 
    3. Acquisition volume does not imply retention quality
==> The cohort retention matrix shows that while customer acquisition occurs consistently, long-term retention remains low across all cohorts, reinforcing the need for post-acquisition retention strategies.

**Key Findings**

**1. Promotions drive the majority of ticket sales**

Promotional tickets account for approximately 59% of total ticket transactions, indicating that promotions are a dominant driver of sales volume. Time-series analysis shows that promotional sales tend to spike during peak periods, contributing to rapid increases in total ticket counts.

**2. Most promotion participants enter via promotions**

Among customers who have participated in promotions, the majority made their first purchase using a promotion. This confirms that promotions are effective as an acquisition mechanism.

**3. Retention differs by first purchase type**

Cohort-based retention analysis reveals a clear behavioural difference:

Customers whose first purchase was a promotion show a lower likelihood of returning for a second purchase.

Customers who began with non-promotional purchases demonstrate stronger retention behaviour, suggesting higher long-term engagement.

This indicates that while promotions are effective at attracting customers, they are less effective at building long-term loyalty on their own.

**Business Implications**

The findings suggest that promotions should be viewed primarily as an acquisition tool, rather than a standalone retention strategy. While they successfully drive initial engagement and short-term sales volume, promotion-first customers tend to have lower retention rates compared to non-promotion customers.

To improve long-term customer value, businesses should consider:

Combining promotions with loyalty or follow-up incentives

Designing targeted retention strategies for promotion-acquired customers

Evaluating success metrics beyond sales volume, such as repeat purchase behaviour

**Conclusion**

Using a structured SCQA approach, this project demonstrates that promotions play a significant role in driving ticket sales but have limited effectiveness in sustaining long-term customer retention. By applying cohort analysis and purchase-sequence logic, the analysis provides a data-driven foundation for more balanced promotional strategies that align short-term growth with long-term customer value.

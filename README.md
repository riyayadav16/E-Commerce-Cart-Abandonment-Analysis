# E-Commerce Customer Journey & Cart Abandonment Analysis

## 1. Project Overview

This project analyzes e-commerce clickstream data to understand customer shopping behavior, identify cart abandonment patterns, and evaluate purchase conversion.

The main objective is to track the customer journey from product viewing to cart addition and purchase, identify drop-off points, and discover opportunities to improve conversion rates.

## 2. Dataset Overview

- **Total Records:** 440,915
- **Total Sessions:** Approximately 94.2K
- **Time Period:** November 2019
- **Data Type:** E-commerce Clickstream Data

## 3. Tools & Technologies

- **MySQL:** Data extraction and querying.
- **Python (Pandas):** Data cleaning and exploratory data analysis.
- **Excel:** Data validation.
- **Power BI:** Dashboard development and visualization.
- **DAX:** Calculated columns, measures, and KPI calculations.

## 4. Key KPIs

- Total Sessions
- View Sessions
- Cart Sessions
- Purchase Sessions
- View-to-Cart Conversion Rate
- Cart-to-Purchase Conversion Rate
- Cart Abandonment Rate
- Abandoned Cart Value
- Daily Revenue
- Average Order Value (AOV)

## 5. Key Business Findings

1. **81% View-to-Cart Drop-off:** A large proportion of browsing sessions did not progress to cart activity.
2. **85.1% Cart Abandonment Rate:** A high percentage of cart sessions did not result in purchases.
3. **$502.5K Abandoned Cart Value:** Significant product value remained in sessions without a completed purchase.
4. **$190K Opportunity:** Products priced between $5 and $15 contributed the highest identified abandoned cart value.
5. **Top 20 Brands:** Accounted for 38.7% of the analyzed brand activity/value metric.

## 6. Power BI Dashboard

### Page 1 – Customer Journey Analysis

- Customer journey funnel (View → Cart → Purchase).
- Total session and conversion KPIs.
- Sequential cart and purchase analysis.
- Cart abandonment rate.
- Weekday and hourly abandonment trends.

### Page 2 – Revenue & Abandonment Analysis

- Daily revenue vs. abandoned cart value.
- Abandoned cart value by price segment.
- Category-wise analysis.
- Brand performance.
- Waterfall chart.
- Interactive date and category slicers.

## 7. DAX Measures

*Assumed table name: `events`. Columns: `event_type`, `user_session`, and `price`.*

### 1. Total Sessions

```dax
Total Sessions =
DISTINCTCOUNT(events[user_session])
```

### 2. View Sessions

```dax
View Sessions =
CALCULATE(
    DISTINCTCOUNT(events[user_session]),
    events[event_type] = "view"
)
```

### 3. Cart Sessions

```dax
Cart Sessions =
CALCULATE(
    DISTINCTCOUNT(events[user_session]),
    events[event_type] = "cart"
)
```

### 4. Purchase Sessions

```dax
Purchase Sessions =
CALCULATE(
    DISTINCTCOUNT(events[user_session]),
    events[event_type] = "purchase"
)
```

### 5. Purchase Sessions Sequential

```dax
Purchase Sessions Sequential =
VAR CartSessions =
    CALCULATETABLE(
        VALUES(events[user_session]),
        events[event_type] = "cart"
    )
VAR PurchaseSessions =
    CALCULATETABLE(
        VALUES(events[user_session]),
        events[event_type] = "purchase"
    )
RETURN
    COUNTROWS(
        INTERSECT(CartSessions, PurchaseSessions)
    )
```

### 6. Cart Sessions Sequential

```dax
Cart Sessions Sequential =
[Cart Sessions]
```

### 7. Cart Abandonment Sessions Sequential

```dax
Cart Abandonment Sessions Sequential =
[Cart Sessions Sequential] -
[Purchase Sessions Sequential]
```

### 8. Cart Abandonment Rate Sequential

```dax
Cart Abandonment Rate Sequential =
DIVIDE(
    [Cart Abandonment Sessions Sequential],
    [Cart Sessions Sequential],
    0
)
```

### 9. Cart-to-Purchase Conversion Rate

```dax
Cart-to-Purchase Conversion Rate =
DIVIDE(
    [Purchase Sessions Sequential],
    [Cart Sessions Sequential],
    0
)
```

### 10. View-to-Cart Conversion Rate

```dax
View-to-Cart Conversion Rate =
DIVIDE(
    [Cart Sessions],
    [View Sessions],
    0
)
```

### 11. Cart Value at Risk

```dax
Cart Value at Risk =
VAR CartSessions =
    CALCULATETABLE(
        VALUES(events[user_session]),
        events[event_type] = "cart"
    )
VAR PurchaseSessions =
    CALCULATETABLE(
        VALUES(events[user_session]),
        events[event_type] = "purchase"
    )
VAR AbandonedSessions =
    EXCEPT(CartSessions, PurchaseSessions)
RETURN
    CALCULATE(
        SUM(events[price]),
        events[event_type] = "cart",
        TREATAS(
            AbandonedSessions,
            events[user_session]
        )
    )
```

### 12. Daily Revenue

```dax
Daily Revenue =
CALCULATE(
    SUM(events[price]),
    events[event_type] = "purchase"
)
```

### 13. Average Order Value (AOV)

```dax
Average Order Value =
DIVIDE(
    [Daily Revenue],
    [Purchase Sessions],
    0
)
```

### 14. Hourly Abandonment (Filtered)

```dax
Hourly Abandonment (filtered) =
IF(
    [Cart Sessions Sequential] < 100,
    BLANK(),
    [Cart Abandonment Rate Sequential]
)
```

## 8. Important Project Terminology

### A. Customer Journey & Sequential Logic

| Term                      | Meaning                                                            |
| ------------------------- | ------------------------------------------------------------------ |
| Sequential Cart           | A cart event occurring after a product view in the same session.   |
| Sequential Purchase       | A purchase event occurring after a cart event in the same session. |
| First Cart After View     | First qualifying cart event after a product view.                  |
| First Purchase After Cart | First qualifying purchase event after cart activity.               |
| Sequential Funnel         | Tracks customer progression in the order View → Cart → Purchase.   |
| Converted Cart Session    | A session with cart activity followed by a purchase.               |
| Cart Abandonment          | Cart activity without a completed purchase.                        |

### B. Calculated Columns & Flags

| Term              | Meaning                                                                      |
| ----------------- | ---------------------------------------------------------------------------- |
| HasCart           | Indicates whether a session contains a cart event (1 = Yes, 0 = No).         |
| CartThenPurchase  | Indicates whether a purchase occurred after cart activity (1 = Yes, 0 = No). |
| Calculated Column | A DAX calculation performed row by row and stored in the data model.         |
| Measure           | A dynamic calculation that responds to report filters.                       |
| user_session      | Identifier used to group customer activities into sessions.                  |

### C. Abandonment & Conversion Logic

| Term                             | Meaning                                                                                |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| Session-Based Abandonment        | Measures abandoned sessions rather than individual products.                           |
| Item-Based Abandonment           | Measures carted products that were not purchased.                                      |
| Sequential Cart-to-Purchase Rate | Percentage of qualifying cart sessions that resulted in purchases.                     |
| Sequential Cart Abandonment Rate | Percentage of qualifying cart sessions that did not convert.                           |
| Item Abandonment Rate            | Percentage of carted items that were not purchased.                                    |
| Value-Based Abandonment          | Measures the monetary value associated with abandoned cart items.                      |
| Cart Value at Risk               | Potential sales value represented by abandoned cart items, not confirmed lost revenue. |

###

## 9. Business Recommendations

- Simplify the checkout process to reduce customer drop-offs.
- Provide transparent product pricing and delivery charges.
- Offer multiple payment options.
- Introduce personalized cart reminder campaigns.
- Analyze high-abandonment price segments and product categories.
- Monitor abandonment patterns by weekday and hour.

## 9. Conclusion

This project demonstrates how MySQL, Python, Excel, and Power BI can be used to analyze e-commerce customer behavior.

By tracking sequential customer journeys, identifying cart abandonment patterns, and analyzing revenue opportunities, businesses can make data-driven decisions to improve conversion rates and reduce potential lost sales.

**Project Category:** Data Analytics | E-Commerce | Customer Journey Analysis | Power BI | Business Intelligence

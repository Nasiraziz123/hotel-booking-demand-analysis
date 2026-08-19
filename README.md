# Hotel Booking Demand Analysis

## Project Overview

This project analyzes hotel booking demand data to identify booking patterns, customer behavior, and factors associated with booking cancellations.

The objective is to help hotels understand demand patterns, identify cancellation risks, improve occupancy planning, and make data-driven business decisions.

The project was developed as an **Excel-based business analytics project**, supported by Python for data preparation and exploratory analysis.

---

# Business Problem

Hotels need to understand:

* When booking demand is highest and lowest.
* Which customer types generate the most bookings.
* Which market segments and distribution channels contribute the most reservations.
* Which factors are associated with higher cancellation rates.
* How customer and booking behavior can be used to improve revenue stability and occupancy planning.

This project analyzes these questions using exploratory data analysis, business-focused metrics, and an interactive Excel dashboard.

---

# Dataset

The dataset contains hotel booking records with information about:

* Hotel type
* Booking details
* Customer type
* Stay duration
* Market segment
* Distribution channel
* Room type
* Pricing information
* Cancellation status
* Previous booking and cancellation history
* Arrival information

### Dataset Size

* **Rows:** 119,390
* **Columns:** 32

---

# Tools Used

## Data Analysis

* Python
* Pandas
* NumPy

## Data Visualization

* Matplotlib
* Seaborn

## Dashboard & Business Analysis

* Microsoft Excel

## Documentation

* Markdown

---

# Project Workflow

## 1. Data Understanding

The dataset was examined to understand:

* Dataset structure
* Column meanings
* Data types
* Booking-related variables
* Customer-related variables
* Cancellation-related variables

---

## 2. Data Cleaning & Quality Assessment

Data quality checks included:

* Missing-value analysis
* Duplicate-record investigation
* Data-type validation
* Consistency checks
* Outlier and data-quality investigation

### Missing Values

Missing values were identified in:

* `country` → 488
* `agent` → 16,340
* `company` → 112,593

### Duplicate Records

The dataset contained:

* **119,390 original records**
* **31,994 exact duplicate records**
* **87,396 unique records**
* **26.80% duplicate rate**

Duplicate records were **identified and investigated** as part of the data-quality assessment.

---

# Feature Engineering

Business-focused features were created to support the analysis, including:

* Total guests
* Total stay duration
* Date-based features
* Lead-time categories
* Cancellation-rate metrics
* Revenue-related metrics
* Booking-demand metrics

These features allowed the raw booking data to be transformed into meaningful business measures.

---

# Exploratory Data Analysis

The project analyzed hotel booking behavior across multiple business dimensions.

## Booking Demand Analysis

The analysis examined:

* Monthly booking demand
* Hotel type
* Customer type
* Market segment
* Distribution channel
* Top booking countries
* Arrival patterns
* Stay duration

---

## Cancellation Analysis

Cancellation behavior was analyzed by:

* Lead-time category
* Deposit type
* Market segment
* Customer type
* Hotel type
* Distribution channel
* Previous cancellation history
* Repeat guests
* Arrival month
* Meal plan
* Room type

Cancellation rates were calculated as:

**Cancellation Rate = Cancelled Bookings / Total Bookings × 100**

---

# Key Business Findings

## 1. City Hotels generated the majority of bookings

City Hotels accounted for approximately **79,330 bookings**, compared with **40,060 bookings** for Resort Hotels.

---

## 2. City Hotels also had a higher cancellation rate

* City Hotel → **41.73%**
* Resort Hotel → **27.76%**

This indicates a significantly higher cancellation risk for City Hotel reservations.

---

## 3. Longer lead times were associated with higher cancellation rates

Cancellation rates increased substantially as booking lead time increased:

* 0–30 days → **18.56%**
* 31–90 days → **37.70%**
* 91–180 days → **44.71%**
* 181+ days → **57.01%**

This suggests that long-lead bookings require stronger cancellation-management strategies.

---

## 4. Non-refundable bookings had an extremely high cancellation rate

Cancellation rates by deposit type were:

* No Deposit → **28.38%**
* Non Refund → **99.36%**
* Refundable → **22.22%**

The non-refundable category had a very high cancellation rate and should be investigated further from a revenue and booking-policy perspective.

---

## 5. Groups had the highest meaningful cancellation rate among market segments

Cancellation rates included:

* Groups → **61.06%**
* Online TA → **36.72%**
* Offline TA/TO → **34.32%**
* Aviation → **21.94%**
* Corporate → **18.73%**
* Direct → **15.34%**
* Complementary → **13.06%**

The `Undefined` category was excluded from the cancellation-rate comparison because it contained only **2 bookings**, making its 100% cancellation rate unreliable for business interpretation.

---

## 6. Transient customers had the highest cancellation rate

Cancellation rates by customer type:

* Transient → **40.75%**
* Contract → **30.96%**
* Transient-Party → **25.43%**
* Group → **10.23%**

Transient customers represent both a large booking segment and a higher cancellation-risk segment.

---

## 7. Online Travel Agencies generated the largest booking volume

Online Travel Agencies represented the largest share of bookings among the major market and distribution segments.

This highlights the importance of OTA relationships while also showing the need to manage dependency and cancellation risk.

---

## 8. August recorded the highest booking demand

Monthly booking analysis showed **August** as the highest-demand month.

This seasonal pattern can support:

* Staffing decisions
* Pricing strategies
* Capacity planning
* Promotional planning

---

## 9. Previous cancellation behavior is an important risk indicator

Customers with previous cancellation history showed substantially different cancellation behavior from customers without previous cancellations.

This suggests that historical customer behavior can be useful when assessing reservation risk.

---

## 10. Distribution channels showed different cancellation patterns

Cancellation rates by distribution channel included:

* TA/TO → **41.03%**
* Corporate → **22.08%**
* GDS → **19.17%**
* Direct → **17.46%**

TA/TO bookings showed the highest meaningful cancellation rate among the major distribution channels.

---

# Business Recommendations

## 1. Strengthen cancellation management for long-lead bookings

Bookings made far in advance showed substantially higher cancellation rates.

Hotels could consider:

* Deposit requirements
* Flexible but controlled cancellation policies
* Confirmation reminders
* Reconfirmation campaigns

---

## 2. Monitor high-risk customer segments

Transient customers showed a high cancellation rate.

Hotels can use historical booking behavior and customer type to identify reservations that may require additional confirmation.

---

## 3. Review group booking policies

The Groups market segment had a high cancellation rate.

Hotels should review:

* Group cancellation policies
* Deposit requirements
* Contract terms
* Advance confirmation procedures

---

## 4. Improve OTA and TA/TO cancellation management

OTAs and TA/TO channels generate substantial booking volume but also show meaningful cancellation risk.

Hotels should balance:

* Distribution reach
* Commission costs
* Cancellation risk
* Direct-booking opportunities

---

## 5. Use seasonal demand patterns for planning

High-demand months such as August can be used for:

* Revenue management
* Staffing
* Inventory planning
* Capacity management

Lower-demand periods can be targeted with appropriate promotional strategies.

---

## 6. Use customer history for reservation-risk assessment

Previous cancellation behavior can help hotels identify customers or reservations that may have higher cancellation risk.

This can support more targeted reservation-management strategies.

---

# Dashboard

The final Excel dashboard provides a consolidated view of booking demand and cancellation behavior.

## Key Performance Indicators

* Total Bookings
* Total Cancellations
* Overall Cancellation Rate
* Average Lead Time
* Average Stay Duration

## Booking Demand

* Monthly Booking Demand
* Bookings by Hotel Type
* Bookings by Customer Type
* Bookings by Market Segment
* Top 10 Countries by Booking

## Cancellation Analysis

* Cancellation Rate by Lead Time Category
* Cancellation Rate by Deposit Type
* Cancellation Rate by Market Segment
* Cancellation Rate by Customer Type
* Cancellation Rate by Hotel Type

---

# Key Project Metrics

| Metric                                              |              Value |
| --------------------------------------------------- | -----------------: |
| Total Bookings                                      |            119,390 |
| Total Cancellations                                 |             44,224 |
| Cancellation Rate                                   |             37.04% |
| Average Lead Time                                   |        104.01 days |
| Average Stay Duration                               |          3.43 days |
| City Hotel Bookings                                 |             79,330 |
| Resort Hotel Bookings                               |             40,060 |
| City Hotel Cancellation Rate                        |             41.73% |
| Resort Hotel Cancellation Rate                      |             27.76% |
| Highest Cancellation Lead-Time Group                |          181+ days |
| Highest Lead-Time Cancellation Rate                 |             57.01% |
| Highest Meaningful Market-Segment Cancellation Rate |    Groups — 61.06% |
| Highest Customer-Type Cancellation Rate             | Transient — 40.75% |
| Highest Distribution-Channel Cancellation Rate      |     TA/TO — 41.03% |

---

# Dashboard Preview

The interactive Excel dashboard summarizes booking demand, customer behavior, and cancellation patterns.

### Dashboard Overview

![Dashboard Overview](./images/Screenshot%20(146).png)

### Booking Demand Analysis
![Booking Demand — Monthly Booking Demand and Hotel Type](./images/Screenshot%20(147).png)

![Booking Demand — Customer Type and Market Segment](./images/Screenshot%20(148).png)

![Booking Demand — Top 10 Countries](./images/Screenshot%20(149).png)

![Cancellation Analysis — Lead Time Category and Deposit Type](./images/Screenshot%20(150).png)

![Cancellation Analysis — Market Segment and Customer Type](./images/Screenshot%20(151).png)

![Cancellation Analysis — Hotel Type](./images/Screenshot%20(152).png)

---

# Project Files

The repository contains the following main files:

```text
Hotel-Booking-Demand-Analysis/
│
├── README.md
│
├── Hotel_Booking_Demand_Analysis.xlsx
│
└── Images/
    ├── Screenshot(146).png
    ├── Screenshot(147).png
    ├── Screenshot(148).png
    ├── Screenshot(149).png
    ├── Screenshot(150).png
    ├── Screenshot(151).png
    └── Screenshot(152).png
```

---

# Conclusion

This project demonstrates how hotel booking data can be transformed into actionable business insights through data cleaning, feature engineering, exploratory analysis, visualization, and business-focused interpretation.

The analysis identified important relationships between cancellations and factors such as:

* Lead time
* Deposit type
* Customer type
* Market segment
* Hotel type
* Distribution channel
* Previous cancellation behavior

The results show that longer lead times are associated with substantially higher cancellation rates, City Hotels have higher cancellation rates than Resort Hotels, transient customers have relatively high cancellation risk, and certain booking channels and market segments require closer cancellation management.

The final Excel dashboard provides a concise business view of booking demand and cancellation behavior, helping hotel management identify high-risk booking patterns, improve occupancy planning, and develop more effective cancellation and revenue-management strategies.

Overall, this project demonstrates an end-to-end **business data analytics workflow**, from raw data assessment and quality investigation through exploratory analysis, visualization, business insights, and actionable recommendations.

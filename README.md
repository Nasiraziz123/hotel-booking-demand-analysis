# Hotel Booking Demand Analysis | Excel Portfolio Project

## Project Overview

This project analyzes hotel booking data to understand booking demand, customer behavior, cancellation patterns, and the factors associated with booking cancellations.

The analysis was completed entirely in **Microsoft Excel**, using data analysis techniques, PivotTables, formulas, charts, and an interactive dashboard to transform raw booking records into meaningful business insights.

The dataset contains **119,390 hotel booking records** from City Hotels and Resort Hotels.

## Business Problem

Hotel cancellations can affect revenue, occupancy planning, staffing, and resource allocation. Understanding cancellation patterns can help hotel management make better operational and commercial decisions.

This project addresses the following business questions:

- What percentage of hotel bookings are canceled?
- How do cancellation rates differ between City Hotels and Resort Hotels?
- How does the time between booking and arrival relate to cancellations?
- Which customer types and market segments have higher cancellation rates?
- How do deposit policies relate to booking cancellations?
- Which months experience the highest booking demand?
- What practical actions could hotels take to reduce cancellation risk?

## Dataset

- **Dataset:** Hotel Booking Demand
- **Total records:** 119,390
- **Total columns:** 32
- **Hotel types:** City Hotel and Resort Hotel
- **Analysis tool:** Microsoft Excel

The dataset includes information about booking status, arrival dates, lead time, length of stay, customer type, market segment, distribution channel, deposit type, and other booking characteristics.

## Tools Used

- **Microsoft Excel:** Data preparation, analysis, calculations, PivotTables, charts, and dashboard development.
- **Excel formulas:** Cancellation-rate calculations, summary metrics, and analysis.
- **Markdown:** Project documentation and GitHub README.

No Python or Python-based data analysis libraries were used in this project.

## Project Workflow

1. **Data understanding:** Reviewed the dataset structure, fields, and booking attributes.
2. **Data quality assessment:** Examined missing values, duplicate records, and data consistency.
3. **Data preparation:** Organized the data and created analysis categories and calculated metrics in Excel.
4. **Exploratory data analysis:** Used PivotTables, formulas, and charts to investigate cancellation patterns and booking demand.
5. **Dashboard development:** Presented key metrics and findings in an Excel dashboard.
6. **Business recommendations:** Translated the findings into practical recommendations for hotel management.

## Data Cleaning and Quality Assessment

The initial data quality assessment identified the following issues:

| Data quality check | Result |
|---|---:|
| Original records | 119,390 |
| Exact duplicate records identified | 31,994 |
| Records remaining after excluding exact duplicates for comparison | 87,396 |
| Duplicate records as a percentage of the original dataset | 26.80% |
| Missing values in `country` | 488 |
| Missing values in `agent` | 16,340 |
| Missing values in `company` | 112,593 |

Duplicate records were identified and investigated as part of the data quality assessment. The figures above describe the duplicate comparison and do not, by themselves, imply that the original dataset was permanently deduplicated.

Missing values were assessed in the context of their fields. In particular, the large number of missing `company` values and the missing `agent` values require consideration when interpreting those fields.

## Exploratory Data Analysis

The analysis focused on the following areas:

- Overall booking and cancellation performance.
- Cancellation rates by hotel type.
- The relationship between lead time and cancellation behavior.
- Cancellation patterns across deposit types.
- Differences between market segments and distribution channels.
- Customer-type cancellation patterns.
- Monthly booking demand.

## Key Business Findings

### 1. Overall Cancellation Performance

- **Total canceled bookings:** 44,224
- **Overall cancellation rate:** 37.04%
- **Average lead time:** 104.01 days
- **Average stay duration:** 3.43 days

Approximately 37% of bookings were canceled, making cancellation management an important area for hotel operations.

### 2. Hotel Type Comparison

| Hotel type | Total bookings | Cancellation rate |
|---|---:|---:|
| City Hotel | 79,330 | 41.73% |
| Resort Hotel | 40,060 | 27.76% |

City Hotels had a higher cancellation rate than Resort Hotels. Hotel management could investigate differences in customer behavior, booking channels, and reservation policies to understand this gap.

### 3. Lead Time and Cancellation

| Lead-time category | Cancellation rate |
|---|---:|
| 0–30 days | 18.56% |
| 31–90 days | 37.70% |
| 91–180 days | 44.71% |
| 181+ days | 57.01% |

The cancellation rate increased across the analyzed lead-time categories. Bookings made further in advance were associated with higher cancellation rates, suggesting that early reservations may require different monitoring and booking policies.

This is an observed association and does not establish that lead time alone causes cancellations.

### 4. Deposit Type

| Deposit type | Cancellation rate |
|---|---:|
| No Deposit | 28.38% |
| Non Refund | 99.36% |
| Refundable | 22.22% |

The Non Refund category had an exceptionally high cancellation rate in this dataset. This result should be validated and interpreted carefully before changing deposit policies, as it may reflect particular booking circumstances or data characteristics.

### 5. Market Segment

| Market segment | Cancellation rate |
|---|---:|
| Groups | 61.06% |
| Online TA | 36.72% |
| Offline TA/TO | 34.32% |
| Aviation | 21.94% |
| Corporate | 18.73% |
| Direct | 15.34% |
| Complementary | 13.06% |

Groups had the highest cancellation rate among the listed market segments. Direct bookings had a considerably lower cancellation rate than bookings from several travel-agency-related segments.

The Undefined segment contained only two bookings and was excluded from meaningful comparison because the sample was too small to support a reliable conclusion.

### 6. Distribution Channel

| Distribution channel | Cancellation rate |
|---|---:|
| TA/TO | 41.03% |
| Corporate | 22.08% |
| GDS | 19.17% |
| Direct | 17.46% |

The TA/TO channel had the highest cancellation rate among the listed distribution channels. This may help management identify channels that require closer monitoring and further investigation.

### 7. Customer Type

| Customer type | Cancellation rate |
|---|---:|
| Transient | 40.75% |
| Contract | 30.96% |
| Transient-Party | 25.43% |
| Group | 10.23% |

Transient bookings had the highest cancellation rate among the listed customer types, while Group bookings had the lowest rate in this particular customer-type comparison.

These results refer to the `customer_type` field and should not be confused with the separate market-segment analysis.

### 8. Monthly Booking Demand

August showed the highest booking demand in the analysis. Understanding seasonal booking patterns can help hotels plan staffing, inventory, pricing, and other operational resources.

## Business Recommendations

Based on the findings, the following actions could be considered:

1. **Monitor high-risk bookings:** Pay closer attention to bookings with long lead times, given their higher observed cancellation rates.
2. **Review City Hotel cancellations:** Investigate why City Hotels experience higher cancellation rates than Resort Hotels.
3. **Evaluate group booking policies:** Review group reservation terms, confirmation procedures, and cancellation conditions.
4. **Investigate deposit-type results:** Validate the unusually high cancellation rate in the Non Refund category before making policy changes.
5. **Review distribution-channel performance:** Work with channels that show higher cancellation rates to understand booking quality and customer behavior.
6. **Plan for seasonal demand:** Use monthly booking patterns to support staffing and operational planning during high-demand periods.
7. **Track performance regularly:** Monitor cancellation rates and booking trends over time to determine whether operational changes are effective.

These recommendations are based on observed patterns in the dataset. Further investigation would be needed to establish causes and estimate the impact of specific interventions.

## Excel Dashboard

The project includes an Excel dashboard designed to present key performance indicators, booking trends, and cancellation patterns in an accessible format.

The dashboard supports the exploration of booking performance and comparisons across hotel types and booking characteristics.

## Key Project Metrics

| Metric | Result |
|---|---:|
| Total bookings | 119,390 |
| Canceled bookings | 44,224 |
| Overall cancellation rate | 37.04% |
| Average lead time | 104.01 days |
| Average stay duration | 3.43 days |
| City Hotel cancellation rate | 41.73% |
| Resort Hotel cancellation rate | 27.76% |
| Duplicate records identified | 31,994 |

## Dashboard Preview

The following screenshots provide visual previews of the project and its Excel analysis.

### Dashboard and Analysis Screenshots

![Hotel booking analysis screenshot 146](images/Screenshot%20(146).png)

![Hotel booking analysis screenshot 147](images/Screenshot%20(147).png)

![Hotel booking analysis screenshot 148](images/Screenshot%20(148).png)

![Hotel booking analysis screenshot 149](images/Screenshot%20(149).png)

![Hotel booking analysis screenshot 150](images/Screenshot%20(150).png)

![Hotel booking analysis screenshot 151](images/Screenshot%20(151).png)

![Hotel booking analysis screenshot 152](images/Screenshot%20(152).png)

## Project Files

- `hotel_booking_demand_analysis.xlsx` — Excel workbook containing the analysis and dashboard.
- `README.md` — Project overview, analytical findings, and business recommendations.
- `images/` — Screenshots used to preview the project on GitHub.

## Skills Demonstrated

- Data analysis using Microsoft Excel
- Data quality assessment
- Data preparation and validation
- PivotTables and formula-based calculations
- Exploratory data analysis
- Data visualization and dashboard development
- Business insight generation
- Analytical communication and documentation

## Conclusion

This project demonstrates how Microsoft Excel can be used to analyze a large hotel booking dataset, identify cancellation patterns, compare booking characteristics, and communicate findings through a dashboard.

The analysis highlights differences in cancellation rates across hotel types, lead-time categories, deposit types, market segments, distribution channels, and customer types. These insights can help guide further investigation and support more informed decisions about booking management and hotel operations.

**Project type:** Data Analytics Portfolio Project  
**Primary tool:** Microsoft Excel  
**Repository:** [Hotel Booking Demand Analysis on GitHub](https://github.com/Nasiraziz123/hotel-booking-demand-analysis)

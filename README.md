
# Customer Behaviour & Marketing Response Analysis

### A Data Analytics Project Supporting a Year-End Gold Membership Marketing Campaign

<img width="922" height="333" alt="images" src="https://github.com/user-attachments/assets/9bd6c9ca-7d73-40aa-b74b-63fdf3772567" />


![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-green)
![Power BI](https://img.shields.io/badge/Tool-Power%20BI-yellow)
![Data Analytics](https://img.shields.io/badge/Domain-Data%20Analytics-purple)

---

## 1. Project Overview

This project examines customer behaviour and historical marketing campaign responses using a dataset containing 2,240 customer records.

The analysis is designed to identify customer characteristics and spending patterns associated with positive responses to previous marketing campaigns.

The business objective is to generate insights that can support a proposed year-end Gold Membership campaign.

The proposed membership offer is priced at **$499, reduced from the regular price of $999**, and includes a 20% discount on purchases. The offer is intended for existing customers through direct telephone marketing.

By analysing historical customer data, this project seeks to identify potential customer segments that may be more receptive to the proposed offer.

## 2. Business Problem

Marketing campaigns require resources, time and effective customer targeting.

Approaching every customer with the same marketing strategy may result in inefficient use of marketing resources.

The business therefore needs to understand:

- Which customer groups have historically responded positively to marketing campaigns?
- What customer characteristics are associated with positive campaign responses?
- Does customer income have a relationship with campaign response?
- Are higher-spending customers more likely to respond positively?
- Can historical customer behaviour help identify potential prospects for the new membership campaign?

This analysis uses historical campaign responses to investigate these questions.

## 3. Project Objectives

The main objectives are to:

1. Analyse historical customer marketing response patterns.
2. Examine the relationship between customer demographics and campaign response.
3. Investigate the relationship between customer income, spending behaviour and campaign response.
4. Identify customer segments with comparatively higher historical response rates.
5. Develop an interactive dashboard to communicate findings.
6. Establish a foundation for predictive modelling to estimate the probability of customer acceptance.

## 4. Research Questions

The analysis is guided by five research questions:

1. Does a customer's education level influence their likelihood of accepting an offer?
2. Which marital status groups are more likely to accept an offer?
3. Does a customer's income level affect their likelihood of accepting an offer?
4. Are customers who spend more money on products more likely to accept an offer?
5. Does household composition affect a customer's likelihood of accepting an offer?

## 5. Dataset Description

The dataset contains **2,240 customer records** and 22 original variables.

Relevant variables include:

| Variable | Description |
|---|---|
| Income | Customer's annual income |
| Education | Customer's education level |
| Marital_Status | Customer's marital status |
| Kidhome | Number of children in the household |
| Teenhome | Number of teenagers in the household |
| MntWines | Amount spent on wines |
| MntFruits | Amount spent on fruits |
| MntMeatProducts | Amount spent on meat products |
| MntFishProducts | Amount spent on fish products |
| MntSweetProducts | Amount spent on sweet products |
| MntGoldProds | Amount spent on gold products |
| Recency | Number of days since the customer's last purchase |
| NumWebVisitsMonth | Number of website visits per month |
| Response | Historical response to a previous marketing campaign |

### Target Variable

The `Response` variable is the target variable for the analysis:

- `1` = Customer accepted the previous campaign.
- `0` = Customer did not accept the previous campaign.

### Initial Dataset Overview

| Metric | Value |
|---|---:|
| Total Customers | 2,240 |
| Positive Responses | 334 |
| Negative Responses | 1,906 |
| Historical Positive Response Rate | 14.91% |

The historical response rate provides a baseline for understanding previous campaign performance.

## 6. Data Preparation and Feature Engineering

Additional variables were created to support customer segmentation and analysis.

These include:

- **Total Spending:** Sum of the six product spending variables.
- **Spending Group:** Categorisation of customers based on total spending.
- **Income Group:** Categorisation of customers based on income.
- **Household Group:** Categorisation based on household composition.

These derived variables make it easier to compare response rates across customer segments.

Data preparation also involves checking missing values, reviewing data types, validating calculated fields and ensuring consistency across customer records.

## 7. Methodology

The project follows a structured data analysis process.

### Phase 1: Data Cleaning and Preparation
- Inspect the dataset.
- Identify missing values and inconsistencies.
- Validate numerical and categorical variables.
- Create additional analytical variables.

### Phase 2: Exploratory Data Analysis
- Examine customer demographics.
- Explore customer spending patterns.
- Review historical campaign response distributions.
- Identify differences between responding and non-responding customers.

### Phase 3: Statistical Analysis
- Calculate positive response rates across customer groups.
- Use correlation analysis to examine relationships between income, total spending and campaign response.
- Interpret the strength and direction of observed relationships.

### Phase 4: Data Visualisation
Develop an interactive Power BI dashboard to communicate the findings through charts, comparisons and key performance indicators.

### Phase 5: Predictive Modelling
Explore the use of binary classification, particularly logistic regression, to estimate the probability of a customer responding positively based on relevant customer characteristics.

Model performance will be evaluated using appropriate classification metrics.

## 8. Tools and Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data cleaning, feature engineering, PivotTables and correlation analysis |
| Power BI | Interactive dashboards and data visualisation |
| Python (Planned) | Statistical analysis and predictive modelling |
| GitHub | Project documentation and version control |

## 9. Dashboard

The Power BI dashboard is designed to present the findings from the five research questions.

Planned dashboard components include:

1. Customer response by education level.
2. Customer response by marital status.
3. Customer response by income group.
4. Customer response by spending group.
5. Customer response by household group.

The dashboard also presents key customer and campaign response indicators.

<!-- Add your Power BI dashboard screenshot here -->
<!-- Example: ![Customer Analysis Dashboard](images/dashboard.png) -->

## 10. Key Findings

This section will document the results obtained from the analysis.

Findings will cover:

- Customer groups with higher historical campaign response rates.
- Differences in response rates across income categories.
- The relationship between total spending and campaign response.
- The influence of household composition on historical response patterns.
- Implications for customer segmentation and marketing strategy.

Results will be updated as the analysis and validation are completed.

## 11. Business Recommendations

The findings will be used to develop evidence-based recommendations for the proposed Gold Membership campaign.

Potential areas of application include:

- Prioritising customer segments with stronger historical response patterns.
- Using spending behaviour to support customer targeting.
- Developing differentiated approaches for different customer groups.
- Using predictive scores to prioritise telephone marketing activities.
- Monitoring actual campaign performance against historical benchmarks.

## 12. Limitations

This analysis uses historical campaign response data.

A positive response to a previous campaign does not necessarily mean that a customer will accept the proposed Gold Membership offer.

Similarly, observed relationships between customer characteristics and campaign response do not establish causation.

The predictive model, if developed, will require appropriate validation before being used to guide actual marketing decisions.

## 13. Project Structure

The repository will be organised as follows:

```text
Customer-Behaviour-Marketing-Response-Analysis/
│
├── data/
│   └── README.md
│
├── excel/
│   └── customer_analysis.xlsx
│
├── powerbi/
│   └── customer_response_dashboard.pbix
│
├── images/
│   └── dashboard.png
│
├── python/
│   └── analysis.py
│
└── README.md
```

*Note: Files will be added as the project progresses. The raw customer dataset should only be published if its licence and privacy conditions permit it.*

## 14. Conclusion

This project demonstrates how customer data can be transformed into meaningful business insights.

By examining customer demographics, income, spending behaviour and household composition, the analysis aims to support more informed customer segmentation and marketing decisions.

The broader objective is to move from generalised marketing approaches towards data-informed customer targeting and predictive decision-making.

---

**Project Category:** Data Analytics | Customer Behaviour | Marketing Analytics | Business Intelligence

**Tools:** Microsoft Excel | Power BI | Python (Planned)

**Author:** Adetosoye Samuel Oluwaseyi


I am open to collaboration on data analysis, statistical analysis, and visualization-related projects. You can reach me via email: [adetosoyesamuel@gmail.com]

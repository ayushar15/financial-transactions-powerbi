# Financial Transactions Analytics | Power BI

A multi-page Power BI report analyzing **1.05M card transactions** from **2,000 customers** ($45.66M total spending). It answers six business questions on spending behavior, customer demographics, credit risk, merchant categories, financial health and transaction failures, the kind of analysis a bank's card or credit analytics team would run.

> 📥 **Download:** [`Project3_FinancialTransaction.pbix`](Project3_FinancialTransaction.pbix) and open it in Power BI Desktop (free). The cleaned data is already in the file.

---

## 🖼️ Dashboard preview
**1. Spending by age group and card brand**
![Spending by age group and card brand](images/rep1-spending-by-age-and-brand.png)

**2. Customer geography by gender**
![Customer geography by gender](images/rep2-customer-geography-by-gender.png)

**3. Credit risk: score band vs limit and spending**
![Credit risk dashboard](images/rep3-credit-risk.png)

**4. Spending by business area and top merchant cities**
![Business areas and merchant cities](images/rep4-business-areas-and-merchant-cities.png)

**5. Customer financial health profile**
![Customer financial health profile](images/rep5-financial-health-profile.png)

**6. Transaction failure analysis**
![Transaction failure analysis](images/rep6-transaction-failure-analysis.png)

## ❓ Business questions & key findings

| # | Question | Key finding |
|---|---|---|
| 1 | How does spending vary across age groups and card brands? | Gen X ($18.4M) and Baby Boomers ($15.3M) drive most revenue. Mastercard and Visa hold 83% of spend, with a similar brand mix in every generation. Customers average about 525 transactions each, so they're already heavily engaged. |
| 2 | Where do customers live, and does that differ by gender? | National footprint with no gender-based regional clusters. The split is 50.8% female and 49.2% male, with near-identical income ($46K vs $45K) and high-spender counts, so gender isn't a useful segment here. |
| 3 | Do credit limits match credit score bands? | Utilization is about 148% across every band, from Poor to Excellent, and limits differ by under $3K. Limits aren't calibrated to risk. |
| 4 | Where is spending concentrated by merchant, category and card type? | Online ($6.75M) is about 12× the top physical city. Top categories are essentials. Debit drives volume and credit drives dollars (56% credit / 44% debit). |
| 5 | Who is financially strongest, and do they drive revenue? | Average credit score is 710, but the average debt-to-income ratio is 1.39. Revenue depends on customers aged 45+, which leaves a weak Millennial pipeline. |
| 6 | Which transaction errors are most common, and where do they cluster? | 16,353 failures (about 2% error rate). Insufficient Balance accounts for 10,100. Service Stations have the most failures (11.46%), and the top 10 categories, all essentials, account for 70%. |

## 🧹 Data preparation
- **MCC enrichment:** mapped Merchant Category Codes to business areas using a JSON lookup, which made the business-area analysis possible
- **Cleaning:** removed non-US entries from Merchant State, dropped a constant Date column, and mapped state abbreviations to full names
- **Standardization:** promoted headers, renamed columns, set data types, and split multi-valued CardType values (e.g. "Debit (prepaid)" → Debit)
- **Segmentation:** added derived **AgeGroup** (Gen Z, Millennial, Gen X, Baby Boomer) and **CreditBand** (Poor to Exceptional) columns
- **Privacy:** removed card numbers, CVV and expiry dates before loading

## 🗂️ Data model
Three tables in a star-style relationship:
- **UsersData:** demographics, income, debt, credit score, location
- **CardsData:** brand, type, credit limit, chip, linked to users by ClientId
- **TransactionsData:** amount, merchant, MCC/business area, errors, linked to cards and users

## ⚙️ Techniques used
- **DAX measures** for KPIs: total spending, average transaction, credit utilization %, debt-to-income, error rate, high-spender count
- **RANKX + ALL()** to rank merchant cities across the full dataset regardless of filters (Top 10 cities)
- **Context manipulation:** a filter-independent baseline column, so each business area's share of failures reads correctly against the portfolio total
- **Custom visuals:** a Sunburst chart (from AppSource) for the CreditBand → CardBrand → CardType hierarchy, plus Azure Maps for customer geography
- Report pages include a project description, data dictionary, data prep notes and a written discussion for each dashboard

## 📊 Dataset
Synthetic banking dataset (users, cards, transactions, and MCC codes) from Kaggle: [Financial Transactions Dataset: Analytics](https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets). The raw files aren't included in this repo because of their size. The cleaned data ships inside the .pbix.

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Excel

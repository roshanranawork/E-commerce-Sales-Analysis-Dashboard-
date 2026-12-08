[README.md](https://github.com/user-attachments/files/36035723/README.md)
# E-Commerce Sales Analysis | Python, Excel, SQL, Power BI and AI
<img width="1326" height="746" alt="image" src="https://github.com/user-attachments/assets/f46f0be2-c7ed-4628-ba40-0d38d1379d31" />


An end-to-end data analytics project that turns a messy e-commerce orders file into business answers. I cleaned the data in **Python**, analysed it in **Excel**, answered the business problems with **SQL (PostgreSQL)**, built an interactive **Power BI** dashboard, and used **AI** to dig deeper into where the business loses money.

## Headline finding

Of **₹38.09 L** in reported sales, only **26.2%** was actually delivered. **52.5%** was returned or cancelled and **21.3%** is still pending. The dashboard headline looks about twice as healthy as the real revenue.

## Business problems solved

| # | Business problem | Key result |
|---|------------------|-----------|
| 1 | How much of reported sales is real, delivered revenue? | Only 26.2% delivered; ₹20.01 L returned or cancelled |
| 2 | Which categories and products drive sales? | Electronics leads with 37.1% of sales; Laptop is the top product |
| 3 | Which cities and payment modes help or hurt? | Pune and Bengaluru are 45% of sales; Wallet, Mumbai and Jaipur lose the most value |
| 4 | How do sales move month to month? | Peak in May (₹7.71 L); sharp dip in March (down about 61% from February) |
| 5 | Can we trust the data? | Several data-quality issues found, including two bugs in the cleaning code |

## Workflow

1. **Python (Pandas, NumPy):** EDA and cleaning in a 17-step notebook: 524 raw rows reduced to 380 clean rows. Removed duplicates, standardised text, validated emails and quantity, converted types, and created `Sales`, `Net_Amount`, `Net_Profit`, `Month`, `Year` and `Weekday`.
2. **PostgreSQL and SQL:** loaded the clean data with SQLAlchemy and wrote queries using GROUP BY, CASE WHEN, CTEs and window functions (SUM OVER, RANK, LAG).
3. **Excel:** pivot-style analysis of sales by category, city, payment mode and order status.
4. **Power BI and DAX:** dashboard with KPI cards, trend, map, category, product, payment and status visuals, plus slicers. Measures: Total Sales, Total Profit, Total Orders, Average Order Value.
5. **AI-assisted analysis:** independent re-check of the numbers, segment drill-downs, root-cause hunting in the cleaning code, scenario sizing, and report drafting.

## Project files

```
├── E-commerce_by_Roshan.ipynb        # Python cleaning and EDA notebook
├── Ecommerce_Unclean_Project.xlsx    # Raw data (524 rows, 15 columns)
├── Clean_Ecommerce.csv               # Cleaned data (380 rows, 21 columns)
├── ECommerce_by_Roshan.pbix          # Power BI dashboard
└── Ecommerce_Business_Problem_Analysis_Roshan.pdf   # Full business problem report
```

## Dataset

Orders from **1 Jan to 30 Jun 2025** across 6 cities, 6 products and 4 categories (Electronics, Fashion, Furniture, Home). Columns include order and customer details, product, quantity, unit price, discount, payment mode, order status and delivery date.

## Key insights and recommendations

- Report **delivered sales** as the headline KPI and track return and cancellation rates.
- Reduce returns first, starting with Laptop, Mumbai, Jaipur and Wallet orders. If every city matched Pune's loss rate, about **₹3.07 L** more sales would be kept.
- Grow Pune and Bengaluru, and promote UPI and COD checkout.
- Plan campaigns around the monthly pattern and investigate the March dip.

## Known limitations

- `Net_Profit` uses an **assumed 20% margin**, not real cost data.
- Delivery dates were parsed month-first, which produced 33 delivery dates earlier than the order date. Fix: `dayfirst=True`.
- Order dates in mixed formats became blanks (47 rows). Fix: `format="mixed"`.
- The discount column became 0 for every row in the cleaned file, so `Net_Amount` equals `Sales` and may be overstated.
- 37 orders have no unit price, so their sales and profit are blank.

## Tools

Python, Pandas, NumPy, SQLAlchemy, PostgreSQL, SQL, Excel, Power BI, DAX

## Author

**Roshan**, Data Analyst

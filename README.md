# Apparel Retail and Sales Analysis

How US clothing store sales have changed since 1992: long-run growth, lost share to online shopping, seasonality, store types and a 12-month forecast.

## Findings

- **Sales reached US$300 billion in 2025**, up from US$117 billion in 1992 and US$257 billion in 2019. These figures include inflation, so real growth is smaller.
- **The pandemic cut sales by 27% in 2020**, and they passed the 2019 level in 2021.
- **Clothing stores lost share.** They took 6.6% of all retail sales in 1992 and 4.1% in 2025. Department stores fell from 10.1% to 0.6%, while online and mail order grew from 2.0% to 17.5%.
- **December is the peak**, at 56% above a typical month. November and December bring in 22% of the year's sales. January is the lowest, 27% below typical.
- **Family clothing stores drove the growth**, with sales 4.5 times their 1992 level. Women's clothing stores sold slightly less in 2025 than in 1992, even before inflation.
- **Sales are quite predictable.** A Holt-Winters model was off by 1.2% on average over the last 12 months, against 5.2% for repeating last year's figure. It expects about US$329 billion for November 2026 to October 2027, up 5% from US$312 billion.

![Annual sales](images/annual_sales.png)

![Share of all retail sales](images/share_of_retail.png)

![Seasonality](images/seasonality.png)

![Store types](images/store_types.png)

![Forecast](images/forecast.png)

## Data

US Census Bureau, [Monthly Retail Trade Survey](https://www.census.gov/retail/), January 1992 to October 2026 (`data/mrtssales92-present.xlsx`, public domain). The notebook writes a tidy version to `data/apparel_monthly_sales_bn.csv`. The latest month is preliminary and may be revised.

## Limits

- Sales are in current dollars, not adjusted for inflation.
- The survey groups sales by type of store. Clothing bought from online-only or general stores is not counted as clothing store sales.
- The forecast assumes recent patterns continue, and it was tested on one 12-month period.

## How to run

```bash
pip install jupyter pandas numpy matplotlib openpyxl statsmodels
jupyter notebook Apparel_Sales_Analysis.ipynb
```

Run the cells in order. The data is in `data/`, and the charts are saved to `images/`.


---

Anshuman Tewary · [GitHub](https://github.com/anshumantewary-pm) · [LinkedIn](https://www.linkedin.com/in/tewary-anshuman/)

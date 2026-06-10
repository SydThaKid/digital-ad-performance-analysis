# Digital Advertising Performance Analysis

I wanted to answer a question every marketing team quietly worries about: when you spread ad budget across TV, radio, and newspaper, are you actually getting your money's worth from each one — or are some channels just along for the ride?

Short answer from the data: **they are not equal.** TV spending tracks strongly with sales. Newspaper barely moves it. A company splitting its budget evenly across all three is almost certainly overpaying for newspaper and underinvesting in what works.

Here's how I got there.

## The question behind the question

It's easy to spend on a channel out of habit. The real question isn't "are we advertising?" — it's "is *this* channel earning its place in the budget?" So I set out to measure how strongly each channel's spend relates to actual sales, and whether putting more money into a channel reliably brings more sales back.

## The data

I used the classic Advertising dataset from Kaggle — 200 campaigns, each with how much was spent on TV, radio, and newspaper (in thousands of dollars) and the sales that followed. It came in clean, so prep was light: I dropped a leftover index column and gave the columns plain names (`TV`, `Radio`, `Newspaper`, `Sales`) so they'd be easy to work with.

## How I approached it

I ran this the way the work actually flows on the job:

- **Python (pandas, matplotlib)** for the cleaning, the correlation analysis, and the charts.
- **SQL (SQLite)** to split campaigns into high- vs. low-spend groups and compare the sales each group produced.
- **Excel** to package the takeaways into a summary a manager could open without touching a line of code.

## What I found

**TV is a strong sales driver. Newspaper is mostly noise.**

| Channel | Correlation with Sales |
|---|---|
| TV | 0.78 (strong) |
| Radio | 0.58 (moderate) |
| Newspaper | 0.23 (weak) |

You can see it instantly in the scatter plots — TV climbs in a tight line, radio is looser, and newspaper is basically a shapeless cloud:

![Channel vs Sales scatter plots](tv_radio_newspaper_vs_sales.png)

**Then I checked it a second way, in SQL.** I split campaigns into above- and below-average spend for each channel and compared their average sales:

| Channel | Sales when spend is high | Sales when spend is low | Difference |
|---|---|---|---|
| TV | 17.48 | 10.43 | **+68%** |
| Newspaper | 15.39 | 12.95 | **+19%** |

Spending more on TV nearly doubles sales. Spending more on newspaper barely changes anything. Two different methods, same conclusion.

## What I'd recommend

If I were handing this to a marketing lead, I'd say:

- **Put more behind TV** — it's the most dependable driver of sales here.
- **Keep radio** — a solid second option that's pulling its weight.
- **Pull back on newspaper** — it returns the least per dollar, and that money would do more on TV or radio.

The even-budget-across-all-three approach is leaving sales on the table. Shifting the newspaper budget toward TV is the clearest win.

## What's in this folder

- `advertising-analysis.ipynb` — the full analysis (Python + SQL)
- `Advertising Budget and Sales.csv` — the raw data
- `tv_radio_newspaper_vs_sales.png` — the main chart
- `ad_performance_summary.xlsx` — the Excel summary
- `queries.sql` — the SQL I wrote
- `README.md` — this file

## A note on the analysis

One thing I paid attention to: a correlation can look real but be statistically meaningless, so I was careful to confirm findings two ways (correlation and SQL segmentation) rather than trusting a single number. The differences here held up under both, which is why I'm comfortable making a budget recommendation off them.

---

*Sydney Bray — Data Analyst & Creative Technologist*
*[LinkedIn](https://www.linkedin.com/in/sydney-m-b-717431144) · [GitHub](https://github.com/SydThaKid)*

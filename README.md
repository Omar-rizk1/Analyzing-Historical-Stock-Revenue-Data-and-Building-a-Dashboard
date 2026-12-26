# Tesla and GameStop: share price against revenue

Does a company's share price follow what it earns? This notebook collects price history and quarterly revenue for Tesla and GameStop, then plots them one above the other so you can compare.

![Tesla's share price and quarterly revenue up to early 2021, on two charts](docs/tesla.png)

## What it does

1. Downloads the full share price history with `yfinance`.
2. Reads quarterly revenue from tables on Macrotrends.
3. Cleans the data by removing empty rows.
4. Draws interactive charts with Plotly.

## Good to know

- This is the final assignment of an IBM Cognitive Class data science course, which provides the questions and the graphing function.
- The saved results stop in March 2021. Run it again for newer data. If Macrotrends has changed its page, the revenue step may need an update.

## Open it

Read [`Final Assignment.ipynb`](Final%20Assignment.ipynb) here on GitHub, or run it with Jupyter:

```bash
pip install notebook yfinance pandas requests beautifulsoup4 html5lib lxml plotly
jupyter notebook
```

# BigBasket Insights

[**Download the Power BI report project (.zip)**](https://raw.githubusercontent.com/ruthrunraja21-bit/BB-dashboard-sample-/main/BigBasket-PowerBI.zip) · [**Explore the Grocery Atlas online**](https://ruthrunraja21-bit.github.io/BB-dashboard-sample-/)

## Power BI Desktop

1. Extract the ZIP. Keep both folders beside **Basket.pbip**.
2. Open **Basket.pbip** in current Power BI Desktop for Windows. Enable Power BI Project support in Preview features if your version requires it.
3. Select **Home → Refresh** to load the embedded data. Select a city or category bar to explore the breakdown.
4. For a single-file copy, choose **File → Save As** and select the Power BI Desktop (.pbix) format.

| Report page | What to explore |
| --- | --- |
| Tamil Nadu sample orders | Compare five cities, categories, vehicles and delivery outcomes. |
| Monthly trends | Track order volume, value, average order size and delivered share across 2025. |
| India financials | Compare FY24 and FY25 in ₹ crore and inspect percentage changes. Positive growth in loss means losses increased. |

With filters cleared, expect **5,000 orders** worth **₹22,15,052**, including cancelled and returned orders. Of these, 4,763 were delivered. Mean delivery time includes delivered orders only.

Refresh reloads embedded snapshots of orders.csv and Finance.csv. Changing a CSV on GitHub does not update the embedded data. Report fields and embedded data were checked programmatically. Desktop rendering remains unverified.

## Web dashboard

Select a city on the map, play through the months or choose a receipt line to open filtered order details. The map uses a simplified Natural Earth outline.
For local use run `python -m http.server 8000` and open http://localhost:8000. The browser checks orders.csv and company.json every five minutes. Preserve column order and use plain comma-free fields for the order file. Use trusted public sample data only.

The Tamil Nadu CSV contains 5,000 simulated orders from calendar 2025. Order value includes cancelled and returned orders unless filtered. Delivered share is relative to the current selection. Export includes filtered rows only.

The India tab uses the supplied BigBasket dashboard data 2025 workbook. Annual figures cover April–March. Monthly figures are simulated. Company sources are workbook attributions and have not been independently verified. The map counts are third-party estimates.


# BigBasket Insights

For GitHub Pages, upload the extracted project contents at the root of main. In Settings → Pages select Deploy from a branch → main → / (root) and Save. The expected address is https://ruthrunraja21-bit.github.io/BB-dashboard-sample-/

For local use run `python -m http.server 8000` and open http://localhost:8000. The browser checks orders.csv and company.json every five minutes. Preserve column order and use plain comma-free fields for the order file. Use trusted public sample data only.

The Tamil Nadu CSV contains 5,000 simulated orders from calendar 2025. Order value includes cancelled and returned orders unless filtered. Delivered share is relative to the current selection. Export includes filtered rows only.

The India tab uses the supplied BigBasket dashboard data 2025 workbook. Annual figures cover April–March. Monthly figures are simulated. Company sources are workbook attributions and have not been independently verified. The map counts are third-party estimates.

## Power BI Desktop
Extract the project keeping both Basket folders beside Basket.pbip. Open Basket.pbip in current Windows Power BI Desktop with Power BI project support enabled. Select Refresh to import the embedded CSV snapshots. Save As PBIX if desired. The report covers the order sample and annual comparison. Click bars to cross-filter. The snapshots are independent of website updates. To switch to hosted CSVs after publishing, replace the Binary.Decompress call in each Power Query with Web.Contents pointing at the corresponding raw CSV URL.

# Trader Performance vs Market Sentiment

This notebook explores the relationship between trader performance 
(Historical Trader Data from Hyperliquid) and Bitcoin Market Sentiment 
(Fear & Greed Index).
Dataset Link -
Historical Trader Data from Hyperliquid- https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing


Fear & Greed Index- https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing



# Files
- `notebook.ipynb` → Jupyter notebook with full analysis, plots, and models
- `requirements.txt` → Python dependencies
- Datasets → Not included in the repo (should be placed locally after download)

# How to Run
1. Install Python 3.9+ and Jupyter Notebook
2. Install required libraries:
   
   pip install -r requirements.txt
   
3. Open the notebook:
   
   jupyter notebook notebook.ipynb

4. Update the dataset paths in the notebook (`historical_data.csv` and `fear_greed_index.csv`).

# Deliverables
- Aggregated CSVs: daily aggregates, trader summary, sentiment summary
- Visualizations: PnL trends, sentiment-based performance, feature importance
- Insights: statistical tests + modeling to predict profitability

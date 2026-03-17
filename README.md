# Trade & Ahead – Stock Market Clustering

**Type:** Unsupervised Learning  
**Tools:** Python, scikit-learn, SciPy, NumPy, Matplotlib

## Problem
Sector-based stock groupings masked the underlying behavioral and financial patterns that actually drive correlated price movement, limiting the quality of portfolio diversification decisions.

## Approach
Applied K-Means and hierarchical clustering to 340 S&P 500 stocks using price, volatility, ROE, cash ratio, P/E ratio, and P/B ratio as features. Scaled all features before clustering to prevent high-value variables from dominating. Used the elbow method to determine optimal K for K-Means and evaluated hierarchical clustering quality using cophenetic correlation across multiple distance metrics and linkage methods.

## Results
- **Cophenetic correlation score: 0.94** (Euclidean distance + average linkage)
- A score of 0.94 indicates an excellent fit between the dendrogram and the original data distances

## Key Findings
- Energy sector had the highest avg volatility at 2.57 — the most speculative cluster
- Utilities and Consumer Staples formed a natural low-risk defensive cluster (volatility ~1.12–1.15)
- Health Care and Consumer Discretionary had the highest avg stock prices ($132 and $128)
- High-growth tech and healthcare stocks clustered together despite belonging to different sectors

## Recommendations
- Use cluster membership rather than sector alone when constructing diversified portfolios
- Avoid over-concentration in the high-volatility Energy and Materials clusters
- Utilities and Consumer Staples provide a reliable hedge against speculative cluster exposure

## Files
| File | Description |
|------|-------------|
| `Trade&Ahead.ipynb` | Full clustering notebook |
| `stock_data.csv` | Raw dataset |

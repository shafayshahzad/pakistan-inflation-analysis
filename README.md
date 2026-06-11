# 🇵🇰 Pakistan Economic Intelligence
## Macroeconomic Drivers of Inflation (2006–2023)

### 📌 Research Question
What are the key macroeconomic factors driving inflation in Pakistan from 2006 to 2023?

### 🛠 Tools & Workflow
World Bank / SBP / PBS → Power Query (ETL) → Excel → Power BI → R (corrplot)

### 📊 Dataset
- **Time Span:** 2006–2023 (18-year annual panel)
- **Variables:** CPI, Exchange Rate, GDP Growth, M2 Money Supply, Lending Rate, Forex Reserves, Trade (% GDP), Govt Expenditure, Real Interest Rate
- **Sources:** World Bank WDI, State Bank of Pakistan, Pakistan Bureau of Statistics

### ⚙️ Data Pipeline
- 11 Power Query ETL transformation steps
- Wide-to-long transposition, multi-source merging
- Lending rate consolidated from 3 sub-period tables
- 4 economic phases classified: Early Period, Stabilization, Reform Period, Crisis Period

### 🔍 Key Findings
| Variable Pair | Correlation (r) |
|---|---|
| CPI ↔ Lending Rate | 0.887 (Very Strong) |
| Exchange Rate ↔ M2 | 0.946 (Very Strong) |
| CPI ↔ GDP Growth | -0.564 (Moderate) |
| CPI ↔ Forex Reserves | -0.404 (Moderate) |

- PKR depreciated **365%** over 18 years (PKR 60 → PKR 280)
- Real interest rate hit **-10.4%** in 2023 — deepest financial repression in the dataset
- Exchange rate depreciation identified as **primary structural driver** of inflation

### 📈 Power BI Dashboard
- 2-page interactive dashboard
- KPI cards, dual-axis time-series charts, scatter plots
- Period slicers for dynamic filtering
- R-script correlation heatmap (corrplot package)

### 🧠 Economic Theory Applied
- Quantity Theory of Money (Fisher)
- Fiscal Dominance Theory (Sargent & Wallace)
- Import Pass-Through Theory
- Financial Repression (McKinnon & Shaw)

### Power BI Dashboard 
https://www.youtube.com/watch?v=3OYZur2oGUQ

### 💡 Skills Demonstrated
`Power BI` `DAX` `Power Query` `ETL` `Excel` `Pivot Tables` `Pearson Correlation` `R` `corrplot` `Econometric Analysis` `Data Visualization`

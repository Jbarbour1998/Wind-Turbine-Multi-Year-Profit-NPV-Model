# Project Brief: Wind Turbine Multi-Year Profit & NPV Model

## Objective
Build a data science project that forecasts a wind turbine's (or small wind farm's) financial performance over its operational lifetime — combining wind resource forecasting, power output modelling, and techno-economic analysis (NPV/IRR) with uncertainty quantification.

## Why this project
- Combines two genuinely strong, evidenced skill areas rather than being a generic ML exercise: energy-sector domain knowledge (clean energy analytics placement) and financial modelling (corporate finance analysis, DCF valuation of an energy stock).
- Directly relevant to renewable energy analytics, asset finance, and O&M forecasting roles — a niche most graduate data science portfolios don't touch.
- Includes a real forecasting/ML component, not just a spreadsheet model, so it demonstrates genuine data science capability alongside financial modelling.

## Target roles this supports
Renewable energy analyst, energy market/trading analyst, asset performance/O&M analytics, junior data scientist in energy/infrastructure, techno-economic analyst.

---

## Proposed Pipeline

### 1. Wind resource data
- Source: ERA5 reanalysis data (Copernicus Climate Data Store, free), or NASA POWER, or UK Met Office historical data
- Pull multi-year hourly/daily wind speed data for a chosen site (pick a real UK location for relevance — e.g. an existing UK wind farm site)

### 2. Power curve modelling
- Use a publicly published manufacturer power curve (e.g. Vestas V90, Siemens Gamesa SG 2.1-114) to convert wind speed → power output
- Account for cut-in/cut-out speeds, and consider air density adjustments if extending scope

### 3. Forecasting component (the core ML/data science piece)
- Build a model to forecast either:
  - Future wind speed (time series forecasting — e.g. SARIMA, Prophet, or an LSTM/GRU), or
  - Future electricity price (using Elexon BMRS historical price data, free UK market data)
- Evaluate forecast accuracy properly (train/test split, appropriate error metrics — MAE/RMSE)

### 4. Revenue modelling
- Combine forecast power output with forecast/historical electricity prices to estimate annual revenue
- Consider modelling both a "sell at wholesale price" scenario and a "fixed PPA price" scenario for comparison

### 5. Cost modelling
- Use publicly available CAPEX/OPEX-per-MW benchmarks (IRENA renewable cost reports, UK DESNZ published cost data)
- Include realistic assumptions: ~95% turbine availability, annual output degradation (~0.5-1%/year), maintenance cost escalation

### 6. Financial analysis
- Build a multi-year cash flow model from the above
- Calculate NPV and IRR across the turbine's assumed operational lifetime (typically 20-25 years)
- Sensitivity analysis on key assumptions (discount rate, price forecast, wind resource variability)

### 7. Uncertainty quantification (stretch goal, strongly recommended if time allows)
- Monte Carlo simulation varying wind resource, price forecasts, and cost assumptions
- Present NPV as a probability distribution rather than a single point estimate — this is a genuinely differentiating, more sophisticated touch

---

## Tech stack
- **Python**: pandas, numpy for data handling
- **Forecasting**: statsmodels/Prophet (simpler) or PyTorch/TensorFlow (LSTM, if going deeper on ML)
- **Visualization**: matplotlib/plotly for output charts, or a Streamlit app (consistent with prior project experience) to make the model interactive
- **Financial calculations**: numpy-financial for NPV/IRR

## Deliverables
1. A working, documented Python pipeline (GitHub repo)
2. A short write-up: methodology, assumptions, key results, and limitations (mirrors the honest "Known Limitations" style already used in the WildCapture write-up)
3. Ideally, an interactive Streamlit dashboard letting a user adjust key assumptions (discount rate, turbine model, site location) and see NPV/IRR update live — ties together prior Power BI/Streamlit/Altair experience

## Known scope risks to flag when developing
- Keep site and cost assumptions realistic and clearly sourced/cited — don't overstate precision on a model built from public benchmark data
- This project should use entirely public data and original code — not anything resembling a former employer's internal tools, data, or client methodology

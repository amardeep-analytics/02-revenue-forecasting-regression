
UK B2B Revenue Forecasting & Commercial Lever ROI (02-revenue-forecasting-regression)


Commercial Bottom Line (£ GBP)

• Marketing Spend ROI: Every £1.00 invested in marketing generates £2.70 in immediate monthly revenue (p < 0.001).

• Sales Headcount Expansion: Each active sales representative adds £2,356.46/month in recurring revenue (p < 0.001).

• Recurring Revenue Momentum: 47.8% of prior-month revenue carries forward into the next month (p < 0.001).

Project Overview & Methodology

This repository models 36 months of UK B2B commercial performance (January 2024 – December 2026, N = 35 usable observations after 1-period lag engineering) using Python (pandas, statsmodels, matplotlib):

1. Data Audit & Time-Series Engineering: Imputed missing marketing spend (2.8%) with the median to prevent skew distortion, parsed Month_Date to datetime64, and engineered Prev_Month_Revenue and Rolling_3M_Avg.
2. 
3. Multicollinearity & Diagnostic Refinement: Variance Inflation Factor (VIF) testing identified collinearity between Inbound_Leads (VIF = 4.32, p = 0.932) and Marketing_Spend_GBP (VIF = 4.25). Removing Inbound_Leads improved Adjusted R² from 0.673 to 0.684 and raised the F-statistic from 18.51 to 25.49 (p = 1.66 × 10⁻⁸).
4. 
5. OLS Assumption Validation: Passed serial autocorrelation checks (Durbin–Watson = 1.859) and residual normality checks (Jarque–Bera p = 0.482).

Repository Structure

• data/UK_B2B_Revenue_TimeSeries.csv — 36-month UK B2B revenue, marketing, lead, and sales headcount dataset.

• notebooks/Day7_TimeSeries_OLS_Baseline.ipynb — Data audit, date parsing, lag/rolling features, and baseline 4-variable OLS model.

• notebooks/Day8_OLS_Diagnostics_Forecast.ipynb — VIF multicollinearity audit, refined 3-variable OLS model, and residual diagnostics.

• visuals/Actual_vs_Predicted_Revenue.png — High-resolution forecast tracking chart (Feb 2024 – Dec 2026).

• reports/UK_B2B_Revenue_Forecasting_Report.docx — Executive Code-to-Decision report with commercial guidance, limitations, and UK GDPR compliance (LO7.6).

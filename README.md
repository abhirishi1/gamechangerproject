Build a clean, single-page interactive Streamlit web application (`app.py`) with a `requirements.txt` (`streamlit`, `numpy`, `pandas`, `plotly`) that runs a 10,000-path Monte Carlo portfolio simulator calibrated to my Swedish personal balance sheet and tax rules. Do NOT include any options overlays (no covered calls or cash-secured puts).

### 1. Portfolio & Tax Baseline (Pre-Loaded Defaults)
- Starting Liquid Net Worth (Jan 1, 2027): 21,252,092 SEK (excluding separate 6,700,000 SEK pension in a 100% global equity index fund compounding at 9.10% net-of-yield-tax & TER, 15.0% volatility).
- Liquidity Shield (Outside ISK, taxed at 30% on interest):
  - Bucket 1A (SEB Cash Bridge): 2,400,000 SEK (earns 0.50% gross / 0.35% net; covers Months 1–24 living expenses).
  - Bucket 1B (SBAB 2-Year Fixed Deposit): 2,800,000 SEK (locked for Years 1–2 at 3.05% pre-tax / 2.135% net; unlocks at end of Year 2 / Month 25).
- Active Invested Capital (16,052,092 SEK = 21.25M minus 5.20M cash/SBAB):
  - Split between Bucket 2 (Defensive Income & Non-AI Ballast, default 30% of active equity = ~4.75M SEK) and Bucket 3 (Global Compounding Growth & Factor Core, default 70% of active equity = ~11.10M SEK + ~200k SEK K4 tax reserve).
  - Single-stock Snowflake (`SNOW`) exposure held in Fidelity NetBenefits (ordinary depot, 0% annual ISK tax): default 500 shares @ 2,936.50 SEK/share (~1.47M SEK), adjustable from 0 to 1,000 shares.
- Swedish 2027+ ISK Tax & Private Banking Credit Rules:
  - ISK flat tax (*schablonskatt*): 1.164% on gross ISK assets (Avanza + Nordnet, excluding Fidelity SNOW) above the 300,000 SEK tax-free floor.
  - Private Banking *värdepapperskredit* (borrowed strictly in SEK on Avanza/Nordnet ISKs, never USD margin):
    - First 600,000 SEK on Avanza PB (<=10% LTV tier) @ 1.49% effective gross.
    - Remaining credit on Nordnet PB Gold (*Portföljbelåning Plus* <=40% qualifying collateral) @ 2.39% effective gross.
    - Fallback rate of 3.79% gross if ISK LTV exceeds 25%.
    - Apply Sweden's 30% interest tax deduction (*ränteavdrag*) so net interest = gross interest * 0.70.

### 2. User-Controllable Sidebar Controls (All Parameters Adjustable Live)
Organize the Streamlit sidebar into 5 collapsible sections with sliders, dropdowns, and checkboxes:
1. **Liquidity & Cash Management:**
   - `seb_cash_bridge_sek`: Slider 1.2M to 4.8M SEK (default 2.4M SEK)
   - `sbab_fixed_deposit_sek`: Slider 0 to 4.0M SEK (default 2.8M SEK)
   - `sbab_gross_rate`: Slider 1.5% to 4.5% (default 3.05%)
   - `sweep_sbab_excess_to_equities`: Checkbox (default True — sweeps cash above 24-month spend into Bucket 3 when SBAB unlocks at Month 25)
2. **Asset Mix & Concentration:**
   - `funds_vs_stocks_ratio`: Slider 0% to 100% Funds/ETFs vs. Individual Stocks (default 50%)
   - `bucket2_defensive_share`: Slider 10% to 60% Defensive Ballast vs. Growth Core (default 30%)
   - `snow_remaining_shares`: Slider 0 to 1,000 shares (default 500 shares)
   - `factor_tilt_alpha_bps`: Slider 0.0% to +3.0% expected gross factor alpha from Momentum (`IWMO`), Small-Cap Value (`AVWS`), Fundamental Value (`PSWD`/`PRUS`), and Managed Futures (`DBMF`) (default +2.15%)
3. **Spending & Dynamic Guardrails:**
   - `monthly_spend_sek`: Slider 60,000 to 160,000 SEK/month (default 100,000 SEK/mo)
   - `cpi_inflation`: Slider 1.0% to 4.0% (default 2.0%)
   - `enable_spending_guardrail`: Checkbox (default False)
   - `guardrail_threshold_sek`: Slider 14.0M to 20.0M SEK (default 18.0M SEK)
   - `guardrail_cut_pct`: Slider 5% to 25% temporary spend reduction below threshold (default 15%)
4. **Private Banking Portfolio Credit (No Options Overlays):**
   - `target_credit_ratio`: Slider 0% to 25% of active net equity (default 15%)
   - `credit_scaling_mode`: Selectbox `["YoY Rebalanced (Positive Years Only)", "Step-Up Every 3 Years (Bull Years)", "One-Time Fixed SEK Loan"]`
   - `avanza_pb_rate` & `nordnet_pb_plus_rate`: Number inputs (defaults 1.49% and 2.39%)
5. **Horizon, Stress Tests & Tax:**
   - `years`: Slider 5 to 25 years (default 10 years)
   - `n_sims`: Selectbox `[2000, 5000, 10000]` (default 10,000)
   - `stress_2027_ai_crash`: Checkbox (default False — injects an immediate -25% AI/US tech crash in Year 1)
   - `include_pension_in_combined`: Checkbox (default True — toggles between Standalone Liquid Wealth and Combined Wealth with the 6.70M SEK Index Pension)
   - `isk_tax_rate_2027`: Number input (default 1.164%)

### 3. Main Dashboard Outputs & Visuals
1. **Top KPI Summary Row (5 Cards):**
   - Year 10 Median Net Wealth (50th Percentile)
   - Year 10 Bear-Market Tail (10th Percentile)
   - Probability Ending Net Liquid >= Starting 21.25M SEK (%)
   - 10-Year Survival Rate (% paths > 0 SEK)
   - Median Max Drawdown (%) & Year 10 Median Credit Payable (SEK)
2. **Interactive Plotly Fan Chart (P10, P25, P50, P75, P90):**
   - Shows the full year-by-year trajectory with shaded P10–P90 and P25–P75 bands, dashed 21.25M SEK starting reference line, and an optional overlay line comparing **0% Unlevered vs. Current Selected Credit Ratio** side-by-side.
3. **Year-by-Year Percentile & Credit Schedule Table + CSV Export:**
   - Displays P10, P25, P50, P75, P90, Median Loan Payable, and Cumulative Net Gains (Wealth Gain + Cumulative Living Expenses Paid) for every year, with a one-click CSV download button.

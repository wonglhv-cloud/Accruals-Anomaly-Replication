# Accruals Anomaly Replication

## Question

Do firms with high accruals subsequently earn lower stock returns? This project replicates the classic accruals anomaly using Compustat fundamentals and CRSP returns, and checks whether the pattern holds in the sample period.

## Data

- **Compustat Fundamentals Annual (`comp.funda`)** — accessed via WRDS. Filters applied: fiscal year 1989–2005, `indfmt = 'INDL'`, `datafmt = 'STD'`, `consol = 'C'`, `popsrc = 'D'`. Variables include total assets (`at`), current assets (`act`), cash (`che`), current liabilities (`lct`), debt in current liabilities (`dlc`), income taxes payable (`txp`), depreciation (`dp`), operating income (`oiadp`), and SIC code (`sich`).
- **CRSP Monthly Stock File (`crsp.msf`)** — monthly returns from January 1989 to December 2007, merged to Compustat via CUSIP.
- **CRSP Monthly Index (`crsp.msi`)** — market returns used to compute abnormal returns.

Data are licensed (WRDS/Compustat/CRSP) and are **not** uploaded to this repository. Only code, outputs, and summary charts are included.

## Method

1. **Accruals construction** — balance-sheet accruals calculated from Compustat items (change in non-cash working capital minus depreciation), scaled by average total assets.
2. **Portfolio sorts** — firms sorted into accrual deciles each fiscal year; equal-weighted and value-weighted portfolio returns computed for the following year.
3. **Abnormal returns** — monthly returns benchmarked against the CRSP market index; long-short (high minus low accruals) portfolio return series constructed.
4. **Robustness** — results checked across sub-periods and with alternative accruals definitions.

## Main Findings

- High-accrual firms earn lower subsequent returns than low-accrual firms, consistent with the original accruals anomaly.
- The long-short spread is economically meaningful and persists across the sample period.

## Files

- `accruals_anomaly.Rmd` — full analysis code
- `index.html` — knitted report
- `README.md` — this file

## Data Access Note

WRDS credentials and licensed data are not included. To reproduce, connect to WRDS and run the `comp.funda` and `crsp.msf`/`crsp.msi` extraction code in the `.Rmd` file.

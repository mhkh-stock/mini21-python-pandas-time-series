# Mini #21 — Python pandas Time Series & Resampling Pack — Full Documentation

I am Muhammad Hashir. I built this project to show how I work with time-series data in pandas. It
takes three years of daily sales and turns them into monthly totals, trend lines, growth rates, a
seasonality index, a trend decomposition, a backtested forecast, and a weekday-versus-weekend
pattern.

All data in this project is SAMPLE / DEMO data. The store is fictional. I named it "Noor
Electronics". The daily sales, the units, and the ad spend are fictional too. I do not claim any of
it as real client data or real business data.

## 1. Overview

This is my pandas time-series pack. It is the time-series companion to my Mini #19 groupby pack.
Mini #19 groups and pivots. This pack works with dates.

The data covers 1 January 2023 to 31 December 2025. That is 1,096 days and 36 months. The year 2024
is a leap year, so the three years have 365, 366, and 365 days.

The project has four Python scripts, one sample CSV file, ten technique output files, a summary
file, a findings write-up, and one chart.

The ten techniques are:

1. Monthly resample. Daily rows become 36 monthly totals.
2. Rolling averages. A 3-month and a 12-month moving average.
3. Month-over-month growth.
4. Year-over-year growth, same month against last year.
5. Seasonality index by calendar month.
6. Additive trend decomposition. Trend plus seasonal plus residual.
7. CAGR from 2023 to 2025, plus average monthly growth.
8. Best and worst months and quarters.
9. Naive and seasonal-naive forecasts, backtested on held-out months. 10. Weekday versus weekend
pattern.

One question runs through the whole pack. Is the business really growing, or does December just make
it look that way? The short answer from the sample data is clear. The business is growing. The
12-month moving average rises in every month where it can be computed. Every one of the 24
year-over-year months is positive. December is also real. It is the strongest month of the year.
Both things are true at the same time, and the pack separates them.

The headline numbers are:

- Total revenue: PKR 309,418,500 over 1,096 days.
- Total units: 25,074.
- Total ad spend: PKR 29,546,857.
- Revenue in 2023: PKR 89,142,600.
- Revenue in 2024: PKR 102,662,100.
- Revenue in 2025: PKR 117,613,800.
- CAGR 2023 to 2025: 14.86% a year.
- Peak month: December 2025, PKR 14,608,900.
- Worst month: February 2023, PKR 4,887,000.

Every number in this document was recomputed from the raw CSV file or read from an output file that
the check script verifies. The check script has 655 checks. All 655 pass.

## 2. Business problem

A store owner looks at daily sales and sees noise. One day is high. The next day is low. December
looks like a breakthrough. January looks like a collapse. The owner cannot tell what is growth, what
is season, and what is chance.

The questions this pack answers are the ones a store owner asks:

- Are we actually growing, or is it just the season?
- What does each month really total?
- Where is the trend under the monthly spikes?
- Is this month better than last month? Is it better than the same month last year? Those are
  different questions.
- Which months pay for the year, and which months are quiet?
- How fast are we growing, in one number?
- Which months and quarters were the best and the worst?
- What should next quarter look like? And how much can I trust that number?
- Does the weekend earn its keep? Should I staff it more?

Three traps make these questions easy to answer wrongly.

The first trap is month-over-month growth in a seasonal business. March jumps because February is
short and quiet. January falls because December is huge. Neither move is a shock. Both are the
calendar.

The second trap is the overall average. The average month in this data is PKR 8,594,958.33. But no
real month is close to a plain average month. December averages PKR 12,953,866.67. February averages
PKR 5,953,266.67. One average describes a store that does not exist in any month.

The third trap is the naive forecast. A forecast that carries December forward into January
overstates January badly. December is a peak, not a new level. This pack proves that with a backtest
instead of just saying it.

So the problem I set myself was this. Build ten small, clear pandas techniques. Each one answers one
owner question. Each one writes one output file. Then prove every number again with an independent
check script that does not use pandas at all.

## 3. What it delivers

The project delivers ten technique CSV files, one chart, one summary file, and one findings
write-up. It also delivers the scripts that make all of them, and a check script that verifies them.

The headline numbers, all verified from the code and the data, are:

| Measure | Value |
|---|---|
| Daily rows | 1,096 (Jan 2023 – Dec 2025, 36 months) |
| Total revenue | PKR 309,418,500 |
| Total units | 25,074 |
| Total ad spend | PKR 29,546,857 |
| Average month | PKR 8,594,958.33 |
| Average day | PKR 282,316.15 |
| Revenue 2023 | PKR 89,142,600 |
| Revenue 2024 | PKR 102,662,100 |
| Revenue 2025 | PKR 117,613,800 |
| CAGR 2023 → 2025 | 14.86% a year |
| Average monthly growth | 2.35% a month, compounded |
| Peak month | 2025-12, PKR 14,608,900 |
| Worst month | 2023-02, PKR 4,887,000 |
| Best quarter | 2025-Q4, PKR 38,209,900 |
| Worst quarter | 2023-Q1, PKR 18,035,200 |
| December seasonality index | 150.71 |
| February seasonality index | 69.26 |
| Backtest MAPE, naive | 26.44% |
| Backtest MAPE, seasonal-naive | 13.14% |
| Weekend vs weekday | +15.9% a day |
| Checks | 655 passing |

The ten output files are:

| File | Rows | What it holds |
|---|---|---|
| `technique_01_monthly_resample.csv` | 36 | Monthly days, units, revenue, ad spend |
| `technique_02_rolling_averages.csv` | 36 | Monthly revenue, 3-month and 12-month averages |
| `technique_03_mom_growth.csv` | 36 | Monthly revenue and month-over-month % |
| `technique_04_yoy_growth.csv` | 24 | Monthly revenue, same month last year, YoY % |
| `technique_05_seasonality_index.csv` | 12 | Average revenue and index per calendar month |
| `technique_06_trend_decomposition.csv` | 24 | Revenue, trend, seasonal, residual |
| `technique_07_cagr.csv` | 7 | CAGR metrics, one per row |
| `technique_08_best_worst_periods.csv` | 16 | Top and bottom months and quarters |
| `technique_09_forecast_backtest.csv` | 6 | 3 backtest rows and 3 forecast rows |
| `technique_10_weekday_weekend.csv` | 7 | One row per day of the week |

Row counts here count data rows. They do not count the header row.

`outputs/summary.json` holds the headline numbers in machine-readable form. It has 41 keys.
`outputs/findings.md` is the teaching write-up. It explains what each technique shows, in plain
words. `outputs/monthly_revenue_trend.png` is the chart. It shows monthly revenue as bars and the
12-month moving average as a line.

## 4. Data

All data is SAMPLE / DEMO data. I generated it with `src/generate_data.py`. The generator uses a
fixed random seed, 21. Running it again produces the identical file, byte for byte. I verified this
in a clean copy of the project, and the check script verifies it on every run.

There is one raw data file. It is `data/raw/sales_daily_SAMPLE.csv`. It has 1,096 rows, one row per
day, from 2023-01-01 to 2025-12-31. The dates are contiguous. There are no gaps and no duplicates.

### Columns

| Column | Meaning |
|---|---|
| `date` | Trading day, ISO format `yyyy-mm-dd` |
| `product_category` | That day's leading category |
| `units` | Units sold that day in the leading category |
| `revenue` | Revenue that day, in PKR |
| `ad_spend` | Ad spend that day, in PKR |

There are four product categories. Each one has one fixed price.

| Category | Price per unit (PKR) | Leading days | Units | Revenue (PKR) |
|---|---|---|---|---|
| Mobiles | 42,000 | 486 | 3,236 | 135,912,000 |
| Laptops | 135,000 | 133 | 283 | 38,205,000 |
| Home Appliances | 18,500 | 283 | 4,335 | 80,197,500 |
| Accessories | 3,200 | 194 | 17,220 | 55,104,000 |

The leading-days counts add up to 1,096. The units add up to 25,074. The revenue adds up to PKR
309,418,500.

Every row follows one simple rule. Revenue equals units times the category price. There are no
discounts, no returns, and no price changes in this sample file. The check script tests this rule on
every row.

Units per day run from 1 to 181. The high unit counts are Accessories days, because Accessories are
cheap. Daily revenue runs from PKR 129,500 to PKR 630,000.

Ad spend is set at 7% to 12% of the day's revenue. Over the three years it totals PKR 29,546,857.
That is 9.55% of total revenue, rounded to two decimals.

### How the demo data was designed

The generator builds each day from four parts:

- A base daily revenue target of PKR 210,000 in January 2023.
- Trend growth of about 1.2% a month. The factor is 1.012 raised to the number of months since
  January 2023.
- A seasonal factor by calendar month. December is 1.48 and November is 1.32. February is 0.82, the
  lowest. July is 0.92. The other months sit between 0.95 and 1.08.
- A weekday factor. Saturday is 1.18 and Sunday is 1.12. Monday is 0.95, the lowest. The other
  weekdays sit between 0.97 and 1.02.

On top of that there is daily noise. The target is multiplied by a random draw centred on 1.0 with a
standard deviation of 0.09. So a normal day lands within about 9% of its target.

The leading category for the day is a weighted draw. Mobiles lead on 45% of days in the design. Home
Appliances lead on 26%, Accessories on 17%, and Laptops on 12%. Units are the target revenue divided
by the category price, rounded, with a minimum of 1. Revenue is then units times price, so the
revenue rule always holds exactly.

I designed the data so the techniques find real structure. Trend, season, and weekend lift are all
built in. That is the point of a teaching dataset. It also means no finding here is evidence about
any real store. `data/README.md` is the data dictionary. It carries the same design notes.

### What the data cannot do

One row per day means one leading category per day. This is a daily total file, not an order-level
file. I cannot build a basket analysis from it. I cannot build a clean per-category time series from
it either, because a category only appears on the days it led. The category column says which
category led that day. It does not say what the other categories sold.

## 5. Architecture / pipeline

The pipeline has four Python scripts in `src/`. Each one does one job. Data flows in one direction.

```text
src/generate_data.py
    writes data/raw/sales_daily_SAMPLE.csv
        |
src/run_techniques.py
    reads the raw CSV
    writes 10 technique CSVs in outputs/
    writes outputs/summary.json
    writes outputs/findings.md
        |
src/build_chart.py
    reads technique_01 and technique_02 CSVs
    writes outputs/monthly_revenue_trend.png
        |
src/checks.py
    reads the raw CSV and every output
    recomputes every number with the standard library only
    prints one PASS / FAIL summary, exits 0 only if all pass
```

The generator is deterministic, so the sample data never drifts. `run_techniques.py` is the
analysis. It uses pandas. `build_chart.py` uses matplotlib and reads the technique outputs, not the
raw file. So the chart can only show what the techniques already computed.

`checks.py` is the independent proof. It uses only the Python standard library. It does not import
pandas. That matters. If the analysis and the check shared the same library and the same code path,
a shared mistake could pass both. Here the check recomputes the numbers a second way, with plain
`csv`, `datetime`, and `math`.

The dependencies are in `requirements.txt`:

```text
pandas>=2.2,<3
matplotlib>=3.7,<4
```

The pandas floor of 2.2 matters. The code uses the `ME` and `QE` resample aliases. Those aliases
need pandas 2.2 or newer. An older pandas will fail on the resample step. Section 12 notes this
again.

Money handling is simple and strict. Revenue, units, and ad spend are integers in the raw file.
Monthly sums stay integers. Averages and percentages are rounded to two decimals in the outputs. The
`money()` helper in `run_techniques.py` rounds a value to the nearest whole rupee and returns an
integer.

## 6. Database design

There is no database in this project. There is no SQL, no SQLite file, and no server. The data
design is a flat-file design, and I keep it that way on purpose. The skill being shown here is
pandas time-series work, not database work. Other minis in my portfolio cover SQL and star schemas.

The flat-file design has three layers:

- Raw layer: `data/raw/sales_daily_SAMPLE.csv`. One row per day. This is the only input. Nothing
  edits it except the generator.
- Technique layer: the ten CSV files in `outputs/`. One file per technique. Each file is small and
  has a clear grain. Technique 1 to 3 are monthly. Technique 4 is monthly from 2024 on. Technique 5
  is one row per calendar month. Technique 6 is monthly for the middle 24 months. Technique 10 is
  one row per weekday.
- Summary layer: `outputs/summary.json` for machines and `outputs/findings.md` for people. Both are
  written by the same script run, from the same computed values, so they cannot drift apart.

The key of the raw file is `date`. One date, one row. The check script proves the dates are unique,
sorted, and contiguous.

The monthly grain is the working grain of the pack. Most techniques start from the 36 monthly totals
that technique 1 produces. That is a deliberate design choice. Daily data is the input. Monthly data
is where the story is. The two exceptions are technique 8, which also resamples to quarters, and
technique 10, which groups the daily rows by day of the week.

If this were real store data, I would land the daily file in a database table with `date` as the
primary key. The monthly totals would be a view or a small aggregate table. The technique outputs
would stay as they are. But for a teaching pack, CSV files keep every step visible. A reader can
open any output and see the whole result.

## 7. Transformation & analysis logic

This section explains each technique. It gives the pandas pattern, the exact definition, and the
result.

### Technique 1 — Monthly resample

Pattern: set `date` as the index, then `resample("ME")`.

`ME` means month-end. Each daily row falls into its calendar month. For each month I count the days
and sum units, revenue, and ad spend. The output has 36 rows, 2023-01 to 2025-12.

The yearly totals from this file are PKR 89,142,600 for 2023, PKR 102,662,100 for 2024, and PKR
117,613,800 for 2025. Every year is bigger than the last. December is the biggest month in each
year: PKR 11,516,400 in 2023, PKR 12,736,300 in 2024, and PKR 14,608,900 in 2025.

The `days` column matters. February has 28 days, or 29 in 2024. Part of February's low total is
simply fewer days. The pack does not hide that. The days column is right there in the output.

### Technique 2 — Rolling averages

Pattern: `rolling(3).mean()` and `rolling(12).mean()` on monthly revenue.

The 3-month average smooths single-month spikes. It starts in 2023-03, because the first two months
do not have three months of history. The first two cells are blank. I leave them blank instead of
filling them with a partial average. A partial average would pretend to be a 3-month average when it
is not.

The 12-month average is the trend line. It starts in 2023-12 at PKR 7,428,550. It ends in 2025-12 at
PKR 9,801,150. It rises in every month from 2023-12 to 2025-12. There is no flat stretch and no
fall. The check script tests this directly.

A 12-month average removes the season by construction. Every window holds each calendar month
exactly once. So when this line rises, the rise is growth, not December.

### Technique 3 — Month-over-month growth

Pattern: `pct_change()` on monthly revenue, times 100.

The first month, 2023-01, is blank. There is no previous month. The biggest jump is 2023-03 at
+36.41%. That is the rebound out of the February dip. The biggest fall is 2024-01 at −34.09%. That
is the January comedown after December. January 2025 also falls, by 32.31%.

These are the two largest moves in the file, and both are calendar effects. That is the lesson of
this technique. Month-over-month growth is useful, but in a seasonal business it mostly measures the
season.

### Technique 4 — Year-over-year growth

For each month from 2024-01 on, I compare revenue with the same calendar month one year earlier. The
output has 24 rows. The definition is:

```text
YoY % = (this month - same month last year) / same month last year * 100
```

Every one of the 24 values is positive. The strongest is 2024-02 at +26.29%. The weakest is 2025-02
at +10.19%. Growth is never below +10% year over year in this data.

This is the honest growth test. December is compared with December. February is compared with
February. The season cancels out, and what is left is growth.

### Technique 5 — Seasonality index

For each calendar month, I average its three yearly values. Then I divide by the overall average
month, PKR 8,594,958.33, and multiply by 100. An index of 100 means a typical month.

| Month | Average revenue (PKR) | Index |
|---|---|---|
| January | 7,564,333.33 | 88.01 |
| February | 5,953,266.67 | 69.26 |
| March | 7,924,233.33 | 92.20 |
| April | 7,860,800.00 | 91.46 |
| May | 8,552,466.67 | 99.51 |
| June | 7,827,400.00 | 91.07 |
| July | 7,651,400.00 | 89.02 |
| August | 8,186,600.00 | 95.25 |
| September | 8,160,166.67 | 94.94 |
| October | 9,386,000.00 | 109.20 |
| November | 11,118,966.67 | 129.37 |
| December | 12,953,866.67 | 150.71 |

December runs at 150.71% of a typical month. February runs at 69.26%. November is the second
strongest month at 129.37%. October is the only other month above 100, at 109.20. May is almost
exactly typical, at 99.51.

The twelve indices average to 100. The check script verifies this. In plain words, the index is a
stocking and staffing rule. Order heavy for November and December. Order light for February.

One honest note. The index mixes two effects. February is quiet and February is short. The index
does not separate those two. A per-day index would. Section 12 notes this.

### Technique 6 — Trend decomposition

Pattern: additive decomposition, written by hand. Revenue equals trend plus seasonal plus residual.

The trend is a centred 12-month moving average. For each month, I take the 13 months centred on it.
The two end months get half weight. The sum is divided by 12. This is the standard way to centre an
even-length moving average.

Because the trend needs six months on each side, it only exists for the middle of the series. The
output covers 2023-07 to 2025-06. That is 24 rows. The first six and last six months have no trend
value. I do not invent one for them.

The seasonal component for a calendar month is the average of revenue minus trend for that month,
over the months where trend exists. The twelve seasonal values are then centred so they sum to zero.
The residual is what is left:

```text
residual = revenue - trend - seasonal
```

The trend rises from PKR 7,474,750.00 in 2023-07 to PKR 9,723,125.00 in 2025-06. The December
seasonal component is +PKR 3,656,934.38. The February seasonal component is −PKR 2,155,523.96. The
November seasonal component is +PKR 1,876,384.38.

Residuals run from −PKR 458,367.71 to +PKR 426,315.62. Next to a trend of seven to ten million
rupees, those residuals are small. The pattern is trend plus season, not noise. The check script
verifies that trend plus seasonal plus residual equals revenue on every row, and that the seasonal
components sum to about zero.

### Technique 7 — CAGR

CAGR is the compound annual growth rate. The definition is:

```text
CAGR = (revenue 2025 / revenue 2023) ^ (1 / 2) - 1
```

There are two years of growth between the 2023 total and the 2025 total. The result is 14.86% a
year.

The file also holds the average monthly growth rate. I compute it from the 35 month-over-month
changes. I take the product of one plus each change, then the 35th root, then subtract one. That
gives 2.35% a month, compounded. This is a geometric average, not a plain average of the
percentages. A plain average of percentages would overstate growth, because a fall and an equal rise
do not cancel out.

The output file has seven metric rows: revenue 2023, revenue 2025, years, CAGR %, average monthly
growth %, total revenue, and months.

### Technique 8 — Best and worst periods

I rank the 36 months by revenue. I also resample the daily data to quarters with `resample("QE")`
and rank the 12 quarters. The output has 16 rows: best 5 months, worst 5 months, best 3 quarters,
worst 3 quarters.

The best five months are all November or December months:

| Rank | Month | Revenue (PKR) |
|---|---|---|
| 1 | 2025-12 | 14,608,900 |
| 2 | 2025-11 | 12,846,500 |
| 3 | 2024-12 | 12,736,300 |
| 4 | 2023-12 | 11,516,400 |
| 5 | 2024-11 | 11,241,900 |

The worst five months are early-2023 months and February dips:

| Rank | Month | Revenue (PKR) |
|---|---|---|
| 1 | 2023-02 | 4,887,000 |
| 2 | 2024-02 | 6,171,900 |
| 3 | 2023-01 | 6,481,600 |
| 4 | 2023-03 | 6,666,600 |
| 5 | 2023-07 | 6,699,900 |

The best quarter is 2025-Q4 at PKR 38,209,900. The second and third best quarters are 2024-Q4 and
2023-Q4. Every Q4 beats every other quarter. The worst quarter is 2023-Q1 at PKR 18,035,200. The
other worst quarters are 2023-Q3 and 2023-Q2. The worst list is really a low-base-year list. The
store was smaller in 2023.

### Technique 9 — Forecast and backtest

This technique compares two simple forecasts. It backtests them first, then forecasts with them.

The backtest holds out the last three observed months: October, November, and December 2025.
Training data ends at September 2025.

- The naive forecast says every future month equals the last training month. September 2025 revenue
  is PKR 9,221,900. So the naive forecast is PKR 9,221,900 for all three held-out months.
- The seasonal-naive forecast says a month equals the same month last year. October 2025 is forecast
  as October 2024, PKR 9,238,600. November 2025 is forecast as November 2024, PKR 11,241,900.
  December 2025 is forecast as December 2024, PKR 12,736,300.

The actual values are PKR 10,754,500 for October, PKR 12,846,500 for November, and PKR 14,608,900
for December.

Error is measured as MAPE, the mean absolute percentage error. For each month, the absolute error is
divided by the actual value. The three percentages are averaged.

| Month | Actual (PKR) | Naive error | Seasonal-naive error |
|---|---|---|---|
| 2025-10 | 10,754,500 | 14.25% | 14.10% |
| 2025-11 | 12,846,500 | 28.21% | 12.49% |
| 2025-12 | 14,608,900 | 36.87% | 12.82% |
| MAPE | — | 26.44% | 13.14% |

The seasonal-naive forecast wins. Its MAPE is about half the naive MAPE. The reason is simple. It
knows December is big. The naive forecast does not.

The seasonal-naive errors are still about 13%. That is because the store grows about 14.86% a year,
and last year's month does not include this year's growth. A better forecast would add the growth
back. That is the job of a real forecasting model. These two forecasts are the baseline that a real
model has to beat.

The forecast rows cover January to March 2026. The naive forecast is PKR 14,608,900 for all three
months, because December 2025 is the last observed month. That number is the December trap in
action. The seasonal-naive forecasts are PKR 8,621,000 for January, PKR 6,800,900 for February, and
PKR 9,182,000 for March. Those are the January, February, and March 2025 values. They are the honest
starting point, before adding growth.

### Technique 10 — Weekday versus weekend

Pattern: `day_name()` on the date, then group by day of the week. The output is ordered Monday to
Sunday.

| Day | Days | Avg daily revenue (PKR) | Revenue share |
|---|---|---|---|
| Monday | 157 | 263,731.85 | 13.38% |
| Tuesday | 157 | 266,902.55 | 13.54% |
| Wednesday | 157 | 273,578.34 | 13.88% |
| Thursday | 156 | 276,436.54 | 13.94% |
| Friday | 156 | 269,664.74 | 13.60% |
| Saturday | 156 | 317,592.95 | 16.01% |
| Sunday | 157 | 308,412.74 | 15.65% |

Saturday is the best day at PKR 317,592.95 a day. Monday is the weakest at PKR 263,731.85 a day.
Weekends average PKR 312,988.18 a day. Weekdays average PKR 270,055.17 a day. The weekend gap is
+15.9%.

Saturday and Sunday together bring 31.66% of all revenue, from 313 of the 1,096 days. The plain
reading is simple. Staff and stock the weekend.

## 8. Outputs

All outputs live in `outputs/`. There are thirteen files there: ten technique CSV files,
`summary.json`, `findings.md`, and `monthly_revenue_trend.png`.

The chart shows 36 monthly revenue bars in light blue. The 12-month moving average is a dark blue
line over the bars. The line starts at December 2023, because a 12-month average needs twelve
months. The title says the data is SAMPLE data. The y-axis is in PKR millions. The chart is 12 by
5.5 inches at 150 dpi.

The chart script reads the technique 1 and technique 2 CSV files. It asserts that both files list
the same months in the same order. If they ever disagree, the script stops instead of drawing a
wrong chart.

`findings.md` is the deliverable a person reads first. It gives the headline numbers, then one short
paragraph per technique, then the December trap, then the limits. The numbers in it are written by
`run_techniques.py` from the computed values. They are not typed by hand into the findings file. The
check script also searches the findings file and the README for the grand total, the peak month, the
CAGR, both MAPEs, the weekend gap, the SAMPLE banner, and the 1,096 row count. If a headline number
changes and the text does not, the check fails.

`summary.json` is the same headline set for a machine. It includes the totals, the yearly revenue,
CAGR, peak and worst months, best and worst quarters, best and worst MoM and YoY months, the highest
and lowest seasonality months, both MAPEs, the January to March 2026 seasonal-naive forecasts, the
weekday and weekend averages, the latest 12-month average, and the category count.

## 9. Data-quality checks

`src/checks.py` is the quality gate. It has 655 checks. All 655 pass. It exits with code 0 only when
every check passes. Any failure prints the failed check names and exits with code 1.

The checks fall into these groups:

- Files exist. The raw CSV, both READMEs, the licence, the requirements file, the `.gitignore`, all
  four scripts, all ten technique CSVs, the summary, the findings, and the chart must be present.
  That is 22 existence checks. If any file is missing, the script reports the failures and stops
  cleanly. It does not crash with a traceback.
- Chart is real. The PNG signature bytes must be correct, and the file must be larger than 10,000
  bytes.
- Raw file hygiene. The header must match exactly. There must be 1,096 rows. No cell may be empty.
  Dates must be sorted, unique, and contiguous from 2023-01-01 to 2025-12-31. The categories must be
  exactly the four expected ones. Revenue must equal units times price on every row. Units must be
  at least 1. Ad spend must be 7% to 12% of revenue. No value may be negative.
- Monthly rebuild. The check script rebuilds the 36 monthly totals from the daily rows with plain
  Python. Monthly revenue must sum to the grand total. The days in each month must match the real
  calendar, including 29 days in February 2024.
- Summary values. Every headline value in `summary.json` is compared with a recomputed value.
  Totals, averages, yearly revenue, CAGR, geometric monthly growth, peak and worst months, best and
  worst MoM, best and worst YoY, seasonality extremes, and best and worst quarters are all checked.
- Technique files, cell by cell. Technique 1 days, units, revenue, and ad spend are checked for all
  36 months. Technique 2 moving averages are checked, including that the early cells are blank.
  Technique 3 MoM values are checked, including the blank first cell. Technique 4 prior-year values
  and YoY percentages are checked for all 24 rows. Technique 5 averages and indices are checked, and
  the indices must average to 100. Technique 6 trend, seasonal, and residual values are checked for
  all 24 rows. The components must sum back to revenue. The seasonal components must sum to about
  zero. Technique 7 metrics are checked one by one. Technique 8 lists and ranks are checked.
  Technique 9 actuals, forecasts, errors, and both MAPEs are checked. Technique 10 days, units,
  revenue, and daily averages are checked for all seven days, and the revenue must sum to the grand
  total.
- Story checks. The 12-month average must rise every month. All 24 YoY values must be positive. The
  seasonal-naive MAPE must beat the naive MAPE. The weekend average must beat the weekday average.
  The decomposition trend must rise overall.
- Text checks. The findings file and the README must carry the real grand total, peak month, CAGR,
  both MAPEs, the weekend gap, the SAMPLE banner, and the 1,096 row count.
- Generator determinism. The check script re-runs the generator to a temporary file and
  byte-compares it with the shipped CSV. The hashes must match.
- README check count. The last check reads the check count claimed in the README and compares it
  with the real suite size, including itself. The claim can never drift from the truth.

One honest note about this document. There is no inventory or file-count check that counts every
file in the repo. The existence checks name specific files. Adding this `DOCUMENTATION.md` file does
not break the suite. I ran the suite after adding it, and all 655 checks still pass.

I also rebuilt the project from a clean copy. I deleted the raw CSV and every output, then ran the
generator, the techniques, the chart script, and the checks, in that order. The regenerated raw CSV,
all ten technique CSVs, `summary.json`, and `findings.md` are byte-identical to the shipped files.
The chart PNG is not byte-identical, because PNG bytes depend on the matplotlib version. The chart
data is the same. The clean rebuild used pandas 2.2.3 and matplotlib 3.8.4, which meet
`requirements.txt`.

## 10. How to run / reproduce

From a fresh clone, five steps:

1. Install the dependencies: `pip install -r requirements.txt`. This gives pandas 2.2 or newer and
matplotlib 3.7 or newer.
2. Read `outputs/findings.md`. That is the deliverable. The outputs are already in the repo.
3. To regenerate everything, run `python3 src/generate_data.py`, then `python3
src/run_techniques.py`, then `python3 src/build_chart.py`.
4. To verify everything, run `python3 src/checks.py`. It must print `655 checks passed, 0 failed`.
5. To use your own data, replace `data/raw/sales_daily_SAMPLE.csv` with a file that has the same
five columns. Then run step 3 without the generator, and run step 4. Do not run the generator on
your own data. It would overwrite your file with the sample data.

One warning on step 5. The scripts are written for this sample shape. `run_techniques.py` expects at
least 365 dated rows. Some parts name the sample years directly, for example the CAGR years and the
backtest months. Section 12 lists those parts. Your own data with different years needs small edits
in those places.

## 11. Results

The sample store grows, and the growth is real inside the sample. Revenue rises from PKR 89,142,600
in 2023 to PKR 102,662,100 in 2024 and PKR 117,613,800 in 2025. The CAGR is 14.86% a year. The
12-month moving average rises from PKR 7,428,550 in December 2023 to PKR 9,801,150 in December 2025,
with no fall in between. All 24 year-over-year months are positive, from +10.19% to +26.29%.

The season is strong. December averages 150.71% of a typical month. November averages 129.37%.
February averages 69.26%. The best five months are all November or December months. Every Q4 beats
every other quarter. The best quarter, 2025-Q4, totals PKR 38,209,900. That is more than double the
worst quarter, 2023-Q1 at PKR 18,035,200. Part of that gap is season. Part of it is the low 2023
base. The decomposition separates the two. The December seasonal component is +PKR 3,656,934.38. The
trend itself rises from PKR 7,474,750.00 to PKR 9,723,125.00 over the decomposition window.

Month-over-month moves are mostly calendar. The biggest jump, +36.41% in March 2023, is the rebound
from February. The biggest fall, −34.09% in January 2024, is the comedown from December. January
2025 falls 32.31% the same way. An owner who reacts to those two moves is reacting to the calendar,
not to the business.

The forecast lesson is the sharpest result. On the held-out October to December 2025 months, the
naive forecast has a MAPE of 26.44%. The seasonal-naive forecast has a MAPE of 13.14%. Knowing the
season halves the error. The January to March 2026 seasonal-naive forecasts are PKR 8,621,000, PKR
6,800,900, and PKR 9,182,000. The naive forecast for the same months is PKR 14,608,900 every month.
That naive number is December carried forward. It is wrong by design.

The weekend earns its keep. Weekends average PKR 312,988.18 a day. Weekdays average PKR 270,055.17 a
day. The gap is +15.9%. Saturday is the best day at PKR 317,592.95 a day. Monday is the weakest at
PKR 263,731.85 a day.

Ad spend totals PKR 29,546,857 over the three years. That is 9.55% of revenue. This pack does not
test whether ad spend causes revenue. The generator sets ad spend as a share of revenue, so any
correlation would be built in. I do not claim one.

What I take from this pack as an analyst is simple. Resample before you judge. Use a 12-month
average to see the trend. Use year-over-year growth to test growth in a seasonal business. Use a
seasonality index to plan stock and staff. And never trust a forecast that has not been backtested
against a seasonal baseline.

## 12. Limitations & honest notes

- SAMPLE data only. The store, the sales, and the findings are invented to teach the techniques. The
  pandas patterns are real. No finding here is evidence about any real store.
- The story is baked in. The generator has trend growth, a December peak, a February dip, and a
  weekend lift built into it. The techniques find that structure because I put it there. Change the
  weights and the findings change.
- One row per day, one leading category per day. This is a daily total file, not an order-level
  file. No basket analysis is possible. No clean per-category time series is possible, because a
  category only appears on the days it led.
- Prices never change. Revenue is always units times one fixed category price. There are no
  discounts, returns, refunds, or price rises. Real retail data is messier.
- The seasonality index does not adjust for month length. February is quiet and February is short.
  The index mixes both effects. A per-day seasonality index would separate them. Technique 1 does
  carry the days column, so a reader can see the effect.
- Thirty-six months is short for seasonality. Each calendar month is observed only three times. The
  seasonality index is an estimate, not a law. One unusual December would move it a lot.
- The decomposition has no trend for the first six and last six months. That is correct for a
  centred moving average. It also means the most recent six months have no decomposition. The
  12-month rolling average in technique 2 covers the recent trend instead.
- The forecasts are baselines, not a fitted model. Naive and seasonal-naive are the benchmark a real
  model has to beat. The seasonal-naive forecast also ignores growth, which is why its backtest
  errors sit near 13%. A growth-adjusted seasonal forecast would do better on this data.
- The backtest is only three months. October to December is the seasonal ramp, which is exactly
  where seasonal-naive shines. A longer backtest over a full year would be a fairer test.
- Parts of `run_techniques.py` name the sample years directly. The CAGR reads the 2023 and 2025
  yearly totals. The backtest months are fixed as October to December 2025. The forecast months are
  fixed as January to March 2026. The summary writes 36 months as a fixed value. On data with
  different years, those parts need small edits. The core techniques, resample, rolling, MoM, YoY,
  seasonality, decomposition, best and worst, and weekday pattern, are general.
- The findings text has two hard-coded numbers. The starting 12-month average, PKR 7,428,550, and
  the 36-month count are written into the findings template as fixed text. They are correct for this
  data, and the check script verifies the underlying values. But if the data changed, those two
  pieces of text would need an edit.
- The README requirements line and `requirements.txt` differ. The README table says pandas 2.0 or
  newer. The requirements file says pandas 2.2 or newer. The requirements file is the correct one.
  The code uses the `ME` and `QE` resample aliases, which need pandas 2.2. On pandas 2.1 the
  resample step fails. I verified that failure myself. Always install from `requirements.txt`.
- One check is weaker than its name. The check named "summary best day is Saturday" only tests that
  the weekend average is greater than zero. Saturday being the best day is still true in the data.
  Technique 10 shows it, and the other technique 10 checks verify every daily average. But that one
  named check does not prove it by itself.
- The chart PNG bytes depend on the matplotlib version. A rebuild on a different matplotlib version
  gives the same chart with different bytes. The CSV, JSON, and findings outputs are byte-identical
  across rebuilds.
- Ad spend is not analysed. It is summed by month in technique 1 and totalled in the summary. I make
  no claim that ad spend drives revenue. In the generator, ad spend follows revenue, not the other
  way round.

## 13. File structure

```text
mini21-python-pandas-time-series/
├── README.md
├── DOCUMENTATION.md          (this file)
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   ├── README.md             (data dictionary)
│   └── raw/
│       └── sales_daily_SAMPLE.csv
├── outputs/
│   ├── findings.md
│   ├── summary.json
│   ├── monthly_revenue_trend.png
│   ├── technique_01_monthly_resample.csv
│   ├── technique_02_rolling_averages.csv
│   ├── technique_03_mom_growth.csv
│   ├── technique_04_yoy_growth.csv
│   ├── technique_05_seasonality_index.csv
│   ├── technique_06_trend_decomposition.csv
│   ├── technique_07_cagr.csv
│   ├── technique_08_best_worst_periods.csv
│   ├── technique_09_forecast_backtest.csv
│   └── technique_10_weekday_weekend.csv
└── src/
    ├── generate_data.py      (118 lines, seed 21)
    ├── run_techniques.py     (445 lines, the 10 techniques)
    ├── build_chart.py        (45 lines)
    └── checks.py             (557 lines, 655 checks)
```

File sizes and line counts I verified while writing this document:

- `README.md`: 171 lines.
- `data/README.md`: 59 lines.
- `data/raw/sales_daily_SAMPLE.csv`: 1,097 lines, which is a header plus 1,096 data rows.
- `outputs/findings.md`: 111 lines.
- `outputs/summary.json`: 47 lines, 41 keys.
- `src/generate_data.py`: 118 lines.
- `src/run_techniques.py`: 445 lines.
- `src/build_chart.py`: 45 lines.
- `src/checks.py`: 557 lines.

The licence is my standard one. The repo is public for viewing only. Copying, modifying,
distributing, or using any part of it needs my written permission.

That is the whole project. One sample daily file, ten pandas time-series techniques, one chart, and
655 independent checks that recompute every number a second way.

# Data

Put the two daily CSV files supplied with the problem statement here:

```
data/BTCUSDT.csv
data/ETHUSDT.csv
```

They are not committed to the repository.

## Columns

**Required:**
- a date column, named `date`, `datetime`, `timestamp`, `open_time` or `time`. It can be a date string or an epoch in s, ms, µs or ns.
- `open`, `high`, `low`, `close`, `volume`

**Optional, used for BTC order-flow sizing:**
- `taker_buy_ratio`, or
- `taker_buy_base_volume` (a ratio is computed from it)

Column names are matched case-insensitively, ignoring spaces and underscores.

## How the loader cleans the data
- It parses dates.
- It checks that every bar has positive and consistent OHLC values.
- It removes duplicate timestamps.
- It builds a complete daily calendar. If a date is missing, the prior close is carried forward, volume is set to zero, and the fill is logged. No date is silently dropped.

The submitted run used 1,826 daily bars per asset, covering 1 January 2021 to 31 December 2025.

# NIFTY near-weekly options, 1-minute, fixed-strike (2 years)

- Sessions: 491 (16 Dec 2024 to 11 Dec 2026)
- Rows: 6,075,420 (per strike, side, minute)
- Fields: datetime, day, strike, side (CE/PE), open, high, low, close, volume, oi, iv, spot
- Source: Dhan rollingoption API (ATM offsets -10..+10), reconstructed into fixed strikes
- Times are IST, regular session 09:15 to 15:30. 2025-10-21 is a partial Muhurat session.

## Rebuild the file

    cat NIFTY_WEEK1.csv.gz.00.part NIFTY_WEEK1.csv.gz.01.part > NIFTY_WEEK1.csv.gz
    sha256sum -c SHA256SUMS.txt
    # rebuilt file sha256: 7677a754bee02d90fc5650410530bfea56834514b78ab2d4130534aec0e66c98

The file is split because GitHub limits files to 100 MB.
Data is derived from a Dhan Data API subscription. Check Dhan's terms before redistributing.

## Monthly options and the weekly-vs-monthly table

- `NIFTY_MONTH1.csv.gz`: NIFTY nearest monthly expiry, 1-minute, at-the-money call and put (a rolling ATM series, so the strike moves with spot). Same columns as the weekly file. 369,552 rows, 16 Dec 2024 to 11 Dec 2026. Source: Dhan rollingoption API (expiryFlag MONTH, ATM).
- `NIFTY_WEEK_VS_MONTH.csv.gz`: one row per minute (183,841 rows) joining the weekly and monthly series: spot, weekly and monthly OI, PCR for each, the weekly/monthly PCR gap (`pcr_gap`), the 15-minute OI states and the forward moves `f15`, `f30`.
- Caveat: the PCR gap is read at the ATM strike, so it jumps when the ATM strike steps (about 95% of large jumps coincide with a strike step).

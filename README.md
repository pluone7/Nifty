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

# Data

## `sample_alerts.csv`

| | |
|---|---|
| Source | [`Vadimkin/ukrainian-air-raid-sirens-dataset`](https://github.com/Vadimkin/ukrainian-air-raid-sirens-dataset), file `datasets/volunteer_data_en.csv` |
| Original compiler | [eTryvoga](https://app.etryvoga.com) volunteer-monitoring Telegram channel |
| License | MIT (© the `ukrainian-air-raid-sirens-dataset` maintainers) |
| Downloaded | 2026-12-20, via `data_loader.download_reference_dataset("volunteer", ...)` |
| Coverage | 2022-02-25 → 2026-12-19 (Europe/Kyiv dates), 124,402 rows, 25 oblasts |
| Size | ~9.7 MB |

Columns: `region, started_at, finished_at, naive, alert_level`. Timestamps are UTC.
`naive=True` means the source could not confirm an end time and estimated it as
`started_at + 30 min`. `alert_level` is a newer upstream column; the pipeline ignores it.

**One change from upstream:** the download was taken mid-day on 2026-12-20, so the
22 rows that started on 2026-12-20 (Kyiv time) were dropped. Keeping a partial final
day would show up as a fake collapse in daily counts and distort the backtest.
Otherwise the file is an exact byte prefix of the upstream CSV (CRLF line endings kept).

The file is committed so that `python main.py` runs offline and reproduces the README
numbers exactly. To refresh it with newer data:

```bash
python -c "from data_loader import download_reference_dataset; \
           download_reference_dataset('volunteer', 'data/sample_alerts.csv')"
```

After a refresh, drop the partial current day the same way, rerun `python main.py`, and
update the numbers in the top-level README.

## Other datasets (not committed)

- `alerts_official_full.csv` (~27 MB): the government-channel dataset from the same
  repository, fetched on demand with `download_reference_dataset('official', ...)`. See
  the top-level README for its oblast → raion methodology change.
- `active_snapshot.csv`: written by `python main.py --fetch-active` (needs an
  alerts.in.ua token).

`.gitignore` ignores everything in `data/` except this README and `sample_alerts.csv`.

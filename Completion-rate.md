## Get completion rates for a given timeframe

```commandline
tracker.py analyze completion_rate [-w] [-m] [-W] [-M] [-s START_DATE] [-e END_DATE] [--json]
```

options:
- **-w, --current_week**: analyze the current week
- **-m, --current_month**: analyze the current month
- **-W, --last_week**: analyze the last week
- **-M, --last_month**: analyze the last month
- **-s START_DATE, --start_date START_DATE**: start date of custom timeframe to analyze (including)
- **-e END_DATE, --end_date END_DATE**: end date of custom timeframe to analyze (including)

output flag:
- **--json** return result as json
```commandline
tracker.py create name task [-p PERIOD] [-g GOAL] [-u UNIT] [--json]
```

## Create a new habit

positional arguments:
- **name**: short name of the habit
- **task**: imperative task description

options:
- **-p PERIOD, --period PERIOD**: period length (accepts a number of days as well as 'day', 'week' or 'month')
- **-g GOAL, --goal GOAL**: required amount of progress per period to complete task
- **-u UNIT, --unit UNIT**: unit of progress, e.g., minutes, meters, pages

output flag:
- **--json**: return result as json
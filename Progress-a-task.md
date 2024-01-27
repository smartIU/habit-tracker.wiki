## Check off or progress the task for a habit

```commandline
tracker.py progress habit [-a AMOUNT] [-d DATE] [-s] [-e] [--json]
```

positional arguments:
- **habit**: id or name of the habit

options:
- **-a AMOUNT, --amount AMOUNT**: amount of progress (default: 1)
- **-d DATE, --date DATE**: date of progress already achieved in the past (default: now)
- **-s, --start**: start measuring minutes whilst you are progressing the task
- **-e, --end**: update the task by the elapsed minutes since calling 'start'

output flag:
- **--json**: return result as json
## Update a habit

```commandline
tracker.py update habit [-n NAME] [-t TASK] [-p PERIOD] [-g GOAL] [-u UNIT] [--json]
```

positional arguments:
- **habit**: id or name of the habit

options:
- **-n NAME, --name NAME**: new name of the habit
- **-t TASK, --task TASK**: new task description
- **-p PERIOD, --period PERIOD**: new period length
- **-g GOAL, --goal GOAL**: required amount of progress per period to complete task
- **-u UNIT, --unit UNIT**: unit of progress, e.g., minutes, meters, pages

output flag:
- **--json**: return result as json
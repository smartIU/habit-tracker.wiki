## Return the longest run streak of all defined habits.

Use the analysis [Max streak](https://github.com/smartIU/habit-tracker/wiki/Max-streak) as follows:

```commandline
tracker.py analyze max_streak
```

to get the longest streak of any habit. Note that the streak length is counted per period, e.g., completing a daily task for a whole week results in a streak of 7, which is longer than two consecutive completions of a weekly habit.

Therefore, it is often more reasonable to use the analysis with a period filter, like:

```commandline
tracker.py analyze max_streak -p week
```

to get the longest streak of all weekly habits.

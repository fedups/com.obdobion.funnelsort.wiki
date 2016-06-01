##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'
      --columnsIn(--name message String --offset 34)
      --where 'not(empty(matches(message, "BEGIN")))'
      --count(-n jobCount)
      --formatOut(-e jobCount -l 2)(-s1)(-e'"jobs"' -l 4)

##### Comments

This example selects lines from the log file that contain the phrase `BEGIN` and counts (`--count`) them.  `--count` does not count a column, it counts the number of rows.

An aggregate (like count) is named with the `-n` parameter, in this case it is `jobCount`.

The first `--formatOut` parameter references this aggregate so that it will be written to the output.  `--formatOut` parameters can specify certain columns for inclusion in the output.  However, as in this example,
the results of an equation (`-e`) are written instead.  Equations must be used to write out the results of an aggregate function for the sole reason that an aggregate is not a column (`--columnsIn`).


##### Try it out

`cmd> funnel @countJobs.fun`

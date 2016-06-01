##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'
      --columnsIn(--name message String --offset 34)
      --where 'not(empty(matches(message, "rowsPerSecond")))'
      --avg(-n avgRPS -e 'toInt(matches(message, "rowsPerSecond\\(([0-9]+)\\)"))')
      --formatOut(-e avgRPS -l 6)(-s1)(-e'"average rows per second"' -l 23)

##### Comments

This example selects lines from the log file that contain the phrase `rowsPerSecond`.  It then searches that line for the number associated with that phrase and converts it to an integer so that the average can be taken.  The average is for all lines selected from the file.  Only one line is written to the output and is formatted by the `--format` parameter.

An aggregate (like avg) is named with the `-n` parameter, in this case it is `avgRPS`.  An average can be taken over a specific column, or as in this example, over the result of an equation (`-e`).

The first `--formatOut` parameter references this aggregate so that it will be written to the output.  `--formatOut` parameters can specify certain columns for inclusion in the output.  However, as in this example,
the results of an equation (`-e`) are written instead.  Equations must be used to write out the results of an aggregate function for the sole reason that an aggregate is not a column (`--columnsIn`).


##### Try it out

`cmd> funnel @averageRowsPerSecond.fun`

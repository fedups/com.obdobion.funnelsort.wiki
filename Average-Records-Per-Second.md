##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'
      --columnsIn(--name message String --offset 34)
      --where 'not(empty(matches(message, "rowsPerSecond")))'
      --avg(-n avgRPS -e 'toInt(matches(message, "rowsPerSecond\\(([0-9]+)\\)"))')
      --formatOut(-e avgRPS -l 6)(-s1)(-e'"average rows per second"' -l 23)

##### Comments

This example selects lines from the log file that contain the phrase `rowsPerSecond`.  It then searches that line for the number associated with that phrase and converts it to an integer so that the average can be taken.  The average is for all lines selected from the file.  Only one line is written to the output and is formatted by the `--format` parameter.


##### Try it out

`cmd> funnel @averageRowsPerSecond.fun`

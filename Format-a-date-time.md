##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'
       --copy original
       --columnsIn
         (--name logTime Date --format 'yyyy-MM-dd HH:mm:ss,SSS')
       --formatOut
         (--equation 'logTime' --length 13 --format'%1$ta %1$tT')
         (--equation '" orig="' --length 6)
         (logTime)

##### Comments

`--format` uses the [Java Formatter rules]().  In this case the date/time will be formatted as the day of the week (Fri) and the time in HH:mm:ss format.

There are two other interesting aspects to this example.  A literal field is being inserted in the output (" orig=").  And notice that logTime when specified as a column reference rather than an equation retains the format from the input file.


##### Try it out

`cmd> funnel @formatDate.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c o --col(-n logTime Date -d'yyyy-MM-dd HH:mm:ss,SSS') --form(-e'logTime' -l13 -d'%1$ta %1$tT')(-e"'\" orig=\"'" -l6)(logTime)`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c o @MyLog.def --form(-e'logTime' -l13 -d'%1$ta %1$tT')(-e"'\" orig=\"'" -l6)(logTime)`

##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'  
       --columnsIn (--name logTime Date --format 'yyyy-MM-dd HH:mm:ss,SSS')
       --stopWhen "date(logTime) > date('2016-05-06', 'yyyy-MM-dd', '=ed')"

##### Comments

The date functions are very flexible and the documentation can be found at [[calander documentation]].

##### Try it out

`cmd> funnel @stopAtTimestamp.fun`

##### Alternatives

Using abbreviations and defaults.

    cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' --col(-n logTime Date -d'yyyy-MM-dd HH:mm:ss,SSS') -s "'date(logTime) > date(\'2016-05-06\', \'yyyy-MM-dd\', \'=ed\')'"

Using a definition file.

    cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' @MyLog.def -s "'date(logTime) > date(\'2016-05-06\', \'yyyy-MM-dd\', \'=ed\')'"
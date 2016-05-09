##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'  
      --columnsIn (--name severity String --offset 24 --length 5)
      --orderBy(severity)
      --duplicate FirstOnly

##### Comments

This will display only 2 records on the console since there are only 2 different severities in the file (INFO and FATAL).  The first INFO and the FIRST FATAL will be kept after the sort.

It is important to remember that duplicate detection is based on the [[orderBy]].  A record is only a duplicate if its keys are exactly the same, and the [[orderBy]] specifies the keys.

##### Try it out

`cmd> funnel @dupFirstOnly.fun`

##### Alternatives

Using abbreviations and defaults.

    cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' --col(-n severity String -o 24 -l 5) --ord(severity) -d f

Using the column specification file.

    cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' @MyLog.def --ord(severity) -d f

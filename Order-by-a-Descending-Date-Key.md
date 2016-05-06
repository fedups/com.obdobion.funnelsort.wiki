##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'  
      --columnsIn (--name logTime Date --format 'yyyy-MM-dd HH:mm:ss,SSS')
      --orderBy(logTime desc)

##### Comments

A date column requires a format so that it can be parsed into a date field.  The length of the column is determined by the length of the format.  A length can be provided if necessary.

This example will sort the rows of the log file in descending time.  There are a few duplicates and because the [[duplicate]] parameter is not provided they are left in the original order from the file.

The `--format` parameter has an abbreviation of `-d`.  This might cause some confusion in that one might expect the abbreviation to be `-f`.  However, abbreviations must be unique and `-f` is the abbreviation for '--field'.  If `-f` is used incorrectly for this example then an odd error will appear: _Unparseable number: "yyyy-MM-dd HH:mm:ss,SSS"_.

##### Try it out

`cmd> funnel @orderByDescDate.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in'  --col(-n logTime Date -d'yyyy-MM-dd HH:mm:ss,SSS') --ord(logTime desc)`

Using a predefined, reusable, column definition for this file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' @MyLog.def --ord(logTime desc)`
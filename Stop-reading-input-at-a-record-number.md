##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --stopWhen 'recordNumber > 10'

##### Comments

This parameter is used to limit the input to the sort.  If the equation evaluates to TRUE on a record then that record is not processed and all remaining records are ignored.

This is a convenient way to create test data by including only a few record from the beginning of a larger file.  Also good for testing new funnel sort commands that are complex and will be processed against much larger files.

##### Try it out

`cmd> funnel @stopAtRecordNumber.fun`

##### Alternatives

Using abbreviations and defaults.

    cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -s "'recordNumber > 10'"
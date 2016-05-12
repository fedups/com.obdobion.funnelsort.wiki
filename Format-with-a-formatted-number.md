##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --copy original
      --columnsIn
         (-n medianHouseholdIncome --offset 19 --length 7 int)
         (-n stateName --offset 26 --length 21 string)
      --formatOut
         (stateName)
         (--equation 'medianHouseholdIncome' --length 8 --format '%(,7d')

##### Comments

The medianHouseholdIncome is a little odd in the file, about half of the values are negative, in order to have interesting data for formatting purposes.  In this example the medianHouseholdIncome will be reformatted when it is written to the output file.

Only computed output can be formatted.  So rather than just using the column name (like stateName is) we use the `--equation` parameter.  Using an equation requires a `length` to be specified, so that is there too.

`--format` uses the [Java Formatter rules](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html).  In this case the number will be right justified (default), negatives will be parenthesized, and commas will be inserted where appropriate.

##### Try it out

`cmd> funnel @formatFormatNumber.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o --col(-n medianHouseholdIncome -o19-l7 int)(-n stateName -o26-l21 string) --format(stateName)(--equation 'medianHouseholdIncome' --length 8 --format "'%(,7d'")`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o @MyDataVariable.def --format(stateName)(-e 'medianHouseholdIncome' -l8 -d "'%(,7d'")`

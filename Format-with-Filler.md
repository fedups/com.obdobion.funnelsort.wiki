##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --copy original
      --columnsIn
         (-n medianHouseholdIncome --offset 19 --length 7 int)
         (-n stateName --offset 26 --length 21 string)
      --formatOut
         (stateName --filler 95)
         (--size 1)
         (--size 4 --filler *)
         (--size 1)
         (medianHouseholdIncome)

##### Comments

This example shows different uses of the filler parameter.  `--filler` is parameter to the --[[formatOut]] parameter, and it usually is left as the default (space).

The first use of filler is for stateName.  stateName is a String field and as such is right trimmed when it is read from the input file.  When it is written out it is filled back to its original size with the 'filler' character.  Normally, this would just put a bunch of spaces at the end and it would be the same as the input.  However, the filler character is being overridden to be an underscore (ascii 95).  This is an example also of specifying the ascii number for a character.

The second (and 4th) use of filler is to insert a single space between fields.  Something like this would be used often when formatting a simple report.  This makes it more readable rather than jamming all of the columns together with no space.

The third use of filler is to create a **** field in the output.  The `size` parameter is the amount of space the field will take in the output.  Since there is no data associated with the field then it is all filler.


##### Try it out

`cmd> funnel @formatComputeColumn.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o --col(-n medianHouseholdIncome -o19-l7 int)(-n stateName -o26-l21 string) --format(stateName -f95)(-s1)(-s4 -f*)(-s1)(medianHouseholdIncome)`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o @MyDataVariable.def --format(stateName -f95)(-s1)(-s4 -f*)(-s1)(medianHouseholdIncome)`

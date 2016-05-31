##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --copy original
      --columnsIn
         (-n medianHouseholdIncome --offset 19 --length 7 int)
         (-n stateName --offset 26 --length 21 string)
      --formatOut
         (stateName)
         (--equation 'metaphone(stateName)' --length 5)
         (medianHouseholdIncome)

##### Comments

The output of this command will insert _new_ data into each row after the stateName.  The equation is evaluated and the result is inserted with a length of 5.  `metaphone` is an algorithm that takes a string parameter and returns a computed value representing the string.


##### Try it out

`cmd> funnel @formatComputedColumn.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o --col(-n medianHouseholdIncome -o19-l7 int)(-n stateName -o26-l21 string) --format(stateName)(-e'metaphone(stateName)' -l5)(medianHouseholdIncome)`


Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o @MyDataVariable.def --format(stateName)(-e'metaphone(stateName)' -l5)(medianHouseholdIncome)`

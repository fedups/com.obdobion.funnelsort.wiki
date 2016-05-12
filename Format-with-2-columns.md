##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --copy original
      --columnsIn
         (-n medianHouseholdIncome --offset 19 --length 7 int)
         (-n stateName --offset 26 --length 21 string)
      --formatOut
         (stateName)
         (medianHouseholdIncome)

##### Comments

This example will [[copy]] the input file in its original order but with only the specified columns ([[columnsIn]]) in the order they are listed (stateName and medianHouseholdIncome).


##### Try it out

`cmd> funnel @formatTwoColumns.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o --col(-n medianHouseholdIncome -o19-l7 int)(-n stateName -o26-l21 string) --format(stateName)(medianHouseholdIncome)`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' -c o @MyDataVariable.def --format(stateName)(medianHouseholdIncome)`

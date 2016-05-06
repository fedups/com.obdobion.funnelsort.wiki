##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'  
       --columnsIn(--name medianHouseholdIncome --offset 19 --length 7 int) 
       --orderBy(medianHouseholdIncome AASC)

##### Comments

The [[orderBy]] direction is AASC, absolute ascending.  This ignores the negative signs and sorts the rows as if the medianHouseholdIncome is always positive.

##### Try it out

`cmd> funnel @orderByAbsInt.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-n medianHouseholdIncome -o19 -l7 int) --ord(medianHouseholdIncome aasc)`

Using a predefined, reusable, column definition for this file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def --ord(medianHouseholdIncome aasc)`

Crazy-short, almost unreadable, concentrated command.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-nmedianHouseholdIncome-o19l7 int) --ord(medianHouseholdIncome aasc)`
##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'
      --columnsIn (-n medianHouseholdIncome --offset 19 --length 7 int)
      --where 'abs(medianHouseholdIncome) > 42000 && abs(medianHouseholdIncome) < 47000'

##### Comments

The --[[where]] parameter is used to limit the output of the sort.  It will be evaluated on each record and if it is `true` then the record will be written to the output.  If it is `false` then the record will be ignore otherwise.

In this example, the data has positive and negative values for the `medianHouseholdIncome`.  This was done to make the data interesting.  But for the purpose of this --[[where]] clause we want to use the absolute value of the medianHouseholdIncome for comparisons.


##### Try it out

`cmd> funnel @whereRange.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-n medianHouseholdIncome -o19l7 int) -w "'abs(medianHouseholdIncome) > 42000 && abs(medianHouseholdIncome) < 47000'"`

Using a definition file for the columns.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def -w "'abs(medianHouseholdIncome) > 42000 && abs(medianHouseholdIncome) < 47000'"`

Using a chained equation where the variable `mhi` is defined and then used for comparisons.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def -w "'mhi:=abs(medianHouseholdIncome); mhi > 42000 && mhi < 47000'"`

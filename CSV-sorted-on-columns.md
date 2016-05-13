##### Command

    'c:/Program Files/funnel/examples/data/MyDataCSV.in' 
      --csv(-h) 
      --columnsIn(--name medianHouseholdIncome --field 6 int)
      --orderBy(medianHouseholdIncome, desc)

##### Comments

Define just one of the columns so that it can be sorted on.  A CSV file uses the `--fields` parameter instead of `--offset` and `--length`.


##### Try it out

`cmd> funnel @csvSort.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataCSV.in' --csv(-h) --col(-n medianHouseholdIncome -f6 int) --ord(medianHouseholdIncome d)`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataCSV.in' @MyDataCSV.def --ord(medianHouseholdIncome d)`

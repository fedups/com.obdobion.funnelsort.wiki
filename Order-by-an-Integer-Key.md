##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'  
       --columnsIn(--name medianHouseholdIncome --offset 19 --length 7 int) 
       --orderBy(medianHouseholdIncome)

##### Comments

An integer key is one without a fractional part (no decimal point).  Commas are allow and so is leading and trailing spaces.  A negative sign, if present, must precede the field.

The [[orderBy]] parameter does not specify the field type (int), that is done in the [[columnsIn]] parameter.

##### Try it out

`cmd> funnel @orderByInt.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-n medianHouseholdIncome -o19 -l7 int) --ord(medianHouseholdIncome)`

Using a predefined, reusable, column definition for this file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def --orderBy(medianHouseholdIncome)`
##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'  
       --columnsIn
         (--name FIPS2 Int --offset 1 --length 1)
         (--name stateName String --offset 26 --length 20)
       --orderBy
         (FIPS2 asc)
         (stateName desc)

##### Comments

The file will be sorted first by the FIPS2 data, which is the second character on each row.  When that is the same on multiple rows the stateName will be used for the sort.  The stateName will be sorted alphabetically in reverse order (DESC), ie: descending.

##### Try it out

`cmd> funnel @multiKey.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-n FIPS2 Int -o1 -l1)(-n stateName String -o26 -l20) --ord         (FIPS2)         (stateName desc)`

Using a predefined, reusable, column definition for this file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def --ord         (FIPS2)         (stateName desc)`
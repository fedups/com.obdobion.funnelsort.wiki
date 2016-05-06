##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable1.in' 
       --columnsIn(--name stateName String --offset 26 --length 20) 
       --orderBy(stateName asc)

##### Comments

The orderBy parameter is used to specify the order for the sorted file.  Ascending (ASC) order is assumed.  The [[columnsIn]] parameter is required since the [[orderBy]] parameter needs a column name.

##### Try it out

`cmd> funnel @oneKey.fun`

##### Alternatives

Using abbreviations and defaults.

`'c:/Program Files/funnel/examples/data/MyDataVariable1.in' --col(-n stateName String -o26) --ord(stateName)`

Using a predefined, reusable, column definition for this file.

`'c:/Program Files/funnel/examples/data/MyDataVariable1.in' @MyDataVariable.def --ord(stateName)`
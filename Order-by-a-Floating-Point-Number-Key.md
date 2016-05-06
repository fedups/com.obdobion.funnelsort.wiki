##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in'  
      --columnsIn(--name populationPercent float --offset 14 --length 5) 
      --orderBy(populationPercent)

##### Comments

An float key is one with a fractional part (there is a decimal point).  The decimal point is not required. And they don't necessarily need to line up in the same column.  Commas are allowed and so is leading and trailing spaces.  A negative sign, if present, must precede the field.

The [[orderBy]] parameter does not specify the field type (float), that is done in the [[columnsIn]] parameter.

##### Try it out

`cmd> funnel @orderByFloat.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --col(-n populationPercent float -o 14 -l 5) --ord(populationPercent)`

Using a predefined, reusable, column definition for this file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' @MyDataVariable.def --orderBy(populationPercent)`
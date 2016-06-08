##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
      --copy ORIGINAL
      --where 'recordsize >= 39'
      --hexdump()

##### Comments

This example will select records with lengths of 39 or more and create a hexidecimal dump of the contents of each one.


##### Try it out

`cmd> funnel @hexDumpRow.fun`


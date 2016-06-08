##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
        --copy ORIGINAL
        --where 'recordsize >= 39'
        --columnsIn 
          (-n stateName             --offset 26 --length 21 string)
          (-n postalCode            --offset  2 --length  2 string)
        --hexdump(statename)(postalCode)
        
##### Comments

This example will select records with lengths of 39 or more and create a hexidecimal dump for two of the columns.


##### Try it out

`cmd> funnel @hexDumpColumns.fun`


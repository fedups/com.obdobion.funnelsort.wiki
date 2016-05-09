##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
       --copy Original

##### Comments

This will display the two files on the console in their original orders.  However, the two files will be collated, where record 1 from both files are written first, then the 2nd records from both files ...

In this example we are simply using the same file twice.  This makes it easier to see the collation effect.

##### Try it out

`cmd> funnel @copyCollate.fun`

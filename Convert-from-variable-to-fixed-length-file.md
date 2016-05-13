##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
       --fixedOut 46 
       --copy ORIGINAL

##### Comments

The input data is in variable length format, end-of-line delimiters are the default CR and LF.  We are converting it to a fixed length output file by making each record 46 bytes in length and removing the CR and LFs.


##### Try it out

`cmd> funnel @convertVariableToFixed.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable.in' --fixedOut 46 -c O`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataFixed.in' --fixedIn 46 --variableOut CR LF -c O`

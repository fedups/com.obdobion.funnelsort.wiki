##### Command

    'c:/Program Files/funnel/examples/data/MyDataFixed.in' 
      --fixedIn 46
      --variableOut CR LF 
      --copy ORIGINAL

##### Comments

The input data is in fixed format, no end-of-line delimiters (hard to read).  Each of the records is 46 characters long.  We are converting it to a variable length output file by adding a carriage return and a line feed after each record.


##### Try it out

`cmd> funnel @convertFixedToVariable.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataFixed.in' --fixedIn 46 --variableOut CR LF -c O`
##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in' 
      --copy original 
      --eolOut < < < SP e n d SP > > > CR LF

##### Comments

Removes the windows CR LF from the end of each row and inserts the list of characters in its place.  Don't just quote a string after the --[[eolOut]] parameter.  eolOut expects a list of characters instead.


##### Try it out

`cmd> funnel @eolWord.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' --copy original --eolOut [ [ [ SP e n d SP ] ] ] CR LF`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c o --eolOut [ [ [ SP e n d SP ] ] ] CR LF`

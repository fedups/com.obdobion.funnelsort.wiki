##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in' --copy original --eolOut LF

##### Comments

Removes the windows CR LF from the end of each row and inserts a simple LF in its place.

It can be difficult to see what is going on here by simply running the example to the console.  Windows "fixes" the end of lines for you and it looks like nothing was done.  If you instead add `-o MyLog.unix` to the command then use an editor to open the file you will see that the end of line is LF.


##### Try it out

`cmd> funnel @dos2unix.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' --copy original --eolOut LF`

Using a predefined definition of the file.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c o --eolOut LF`

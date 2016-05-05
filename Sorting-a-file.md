##### Command

`"c:/Program Files/funnel/examples/data/MyDataVariable.in"`

##### Comments

It doesn't get much simpler than this.  The input file is read and sorted on the entire contents of each record.  Then it is displayed on the console.

##### Try it out

`cmd> funnel @sortSingleFile.fun`

##### Alternatives

This could also have been run like this `cmd> funnel "'c:/Program Files/funnel/examples/data/MyDataVariable.in'"`.  But like all examples, the actual commands (as simple as they are in this case) are stored in a file rather than retyping them each time you want to run the example.
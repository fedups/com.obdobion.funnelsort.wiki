##### Command

`"c:/Program Files/funnel/examples/data/MyDataVariable1.in" "c:/Program Files/funnel/examples/data/MyDataVariable2.in"`

##### Comments

It doesn't get much simpler than this.  The input file is read and sorted on the entire contents of each record.  Then it is displayed on the console.

##### Try it out

`cmd> funnel @sortMultipleFiles.fun`

##### Alternatives

`cmd> funnel "'c:/Program Files/funnel/examples/data/MyDataVariable1.in' 'c:/Program Files/funnel/examples/data/MyDataVariable2.in'" --replace` 

Or abbreviated: `cmd> funnel "'c:/Program Files/funnel/examples/data/MyDataVariable1.in' 'c:/Program Files/funnel/examples/data/MyDataVariable2.in'" -r` 
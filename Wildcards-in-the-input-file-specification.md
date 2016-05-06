##### Command

`'c:/Program Files/funnel/examples/data/MyDataVariable?.in'`

##### Comments

There are three files with similar names in the data directory: MyDataVariable, MyDataVariable1 and MyDataVariable2.  Only the last two of these files are selected because the first one does not have a number.  The '?' means that there must be a character at that position.

In this example, the two files will be merged together.

##### Try it out

`cmd> funnel @sortWildFile.fun`

##### Alternatives

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyDataVariable?.in'`
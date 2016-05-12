##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in' --copy original
      --columnsIn(--name contents String --length 100)
      --formatOut(--equation 'ucase(contents)' --length 100)

##### Comments

Define a column that spans the entire contents of a row.  Then format it on output to use an equation that changes the value to all upper case (ucase).


##### Try it out

`cmd> funnel @upperCase.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c o --col(-n contents String -l 100) --form(-e"'ucase(contents)'" -l100)`
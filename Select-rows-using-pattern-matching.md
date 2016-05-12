##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in'
       --columnsIn (-n contents --length 100 String)
       --where 'not(empty(match(contents, " [0-9]{2} ")))'

##### Comments

The purpose of this example is to show the richness of the string comparison in the --[[where]] clause.  There are 3 functions in the equation; match, empty, and not.  

The `match` function accepts 2 parameters, the data (`contents` in this example) and the pattern.  `match` returns the part of the string that was matched.  In this case we looking for any pair of digits that have a space on either side.  Use [Java Pattern Matching](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html) documentation for options in constructing a pattern.

The `empty` funtion accepts a single parameter of type `string`.  In this case it is the result of the `match` function.  If the `match` function does not find a match then it returns an empty string ("").  `empty` returns a boolean `true` if the string is empty.

The final function is `not`.  It accepts a boolean as a parameter and flips it to the opposite value.  So a false becomes a true and vis-a-versa.


##### Try it out

`cmd> funnel @wherePattern.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' --col(-n contents -l100 String) -w "'not(empty(match(contents, \" [0-9]{2} \")))'"`

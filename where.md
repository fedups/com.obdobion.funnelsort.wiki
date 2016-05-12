`-w --where <string>` _(optional)_

Rows that evaluate to TRUE are selected for Output.  See [Algebrain](https://github.com/fedup41/algebrain/wiki)
        for details.  Columns are used as variables in this [Algebrain](https://github.com/fedup41/algebrain/wiki) equation.
        Although no value is required, if you specify one you must specify at
        least 1.

#### TIP

Double quote the parameter (string) so that the DOS command line processor properly handles the embedded control characters.

`<DoubleQuote><SingleQuote>YourEquationHere<SingleQuote><DoubleQuote>`

As in: `--where "'medianHouseholdIncome >= 30000 && medianHouseholdIncome < 40000'"`

Also, if a quoted literal is needed in the equation then escape the single quotes.  

As in: `--where "'rtrim(stateName) = \'Illinois\''"`

##### Examples

[[Select rows where condition is true]]

[[Select rows using pattern matching]]
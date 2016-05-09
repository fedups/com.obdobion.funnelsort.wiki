`-s --stopWhen <string>` _(optional)_

The sort will stop reading input when this equation returns TRUE.  See
        [Algebrain](https://github.com/fedup41/algebrain/wiki) for details.  Columns are used as variables in this
        [Algebrain](https://github.com/fedup41/algebrain/wiki) equation.
        Although no value is required, if you specify one you must specify at
        least 1.


##### TIP

Double quote the parameter (string) so that the DOS command line processor properly handles the embedded control characters.

`<DoubleQuote><SingleQuote>YourEquationHere<SingleQuote><DoubleQuote>`

As in: `--stopWhen "'recordnumber > 100'"`

Also, if a quoted literal is needed in the equation then escape the single quotes.  

As in: `--stopWhen "'rtrim(stateName) = \'Illinois\''"`

##### Examples

[[Stop reading input at a record number]]

[[Stop reading input at a timestamp]]

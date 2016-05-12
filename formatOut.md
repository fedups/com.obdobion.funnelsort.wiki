`--formatOut ()` _(optional)_

Column references defining the output file layout.
        Although no value is required, if you specify one you must specify at
        least 1.

#### Parameters
    
* `positional <string>` _(optional)_

    A previously defined column name.

* `-e --equation <string>` _(optional)_

    Used instead of a column name, this will be evaluated with the result written to the output.
    
* `-d --format <string>` _(optional)_

    The format for converting the contents of the data to be written. Use [Java Formatter rules](https://docs.oracle.com/javase/8/docs/api/java/util/Formatter.html) for making the format.  The format must match the type of the data. 

* `-l --length <integer>` _(optional)_

    The length of the key in bytes.
            The value must be from 1 to 255 inclusive.
             If not specified then the [[columnsIn]] definition length will be used.

* `-s --size <integer>` _(optional)_

    The number of characters this field will use on output. If not specified then the length will be used.
            The value must be from 1 to 255 inclusive.

* `-o --offset <integer>` _(optional)_

    The zero relative offset from the beginning of the input data field.  
            The value must be at least 0.
            If unspecified, the default will be 0.

* `-f --filler <byte>` _(optional)_

    The trailing filler character to use for a short field.  The default is a space.

##### Examples

[[Format with 2 columns]]

[[Format with computed column]]

[[Format with Filler]]

[[Format with a formatted number]]

[[Format a date/time]]
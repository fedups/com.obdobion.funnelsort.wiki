`--formatOut ()`

Column references defining the output file layout.
        Although no value is required, if you specify one you must specify at
        least 1.

#### Parameters

* `positional <string>`

    A previously defined column name.

* `-l --length <integer>`

    The length of the key in bytes.
            The value must be from 1 to 255 inclusive.
            If unspecified, the default will be 255.

* `-s --size <integer>`

    The number of characters this field will use on output.
            The value must be from 1 to 255 inclusive.
            If unspecified, the default will be 255.

* `-o --offset <integer>`

    The zero relative offset from the beginning of a row.  This will be
            computed, if not specified, to be the location of the previous
            column plus the length of the previous column.  Most often this
            parameter is not needed.
            The value must be at least 0.
            If unspecified, the default will be 0.

* `-f --filler <byte>`

    The trailing filler character to use for a short field.

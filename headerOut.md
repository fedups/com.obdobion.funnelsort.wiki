`--headerOut ()` _(optional)_

Column references defining the output file header layout.  Although no value is required, if you specify one you must specify at        least 1.


#### Parameters

* `positional <string>` _(optional)_

    A previously defined column name.
    
* `-e --equation <equ>` _(optional)_

    Used instead of a column name, this will be evaluated with the
                result written to the output.
    
* `positional <enum>`

    The data type to be written.  Defaults to the columnIn data type.
                Upper vs lower case matters.
                Possible choices are: String Integer Float BInteger BFloat Date 
                Byte Filler 
    
* `-d --format <string>` _(optional)_

    The format for converting the contents of the data to be written.
                Use Java Formatter rules for making the format.  The format must
                match the type of the data.
                Upper vs lower case matters.
    
* `-l --length <integer>` _(optional)_

    The length of the key in bytes.
                The value must be from 1 to 255 inclusive
                If unspecified, the default will be 255.
    
* `-s --size <integer>` _(optional)_

    The number of characters this field will use on output.
                The value must be from 1 to 255 inclusive
                If unspecified, the default will be 255.
    
* `-o --offset <integer>` _(optional)_

    The zero relative offset from the beginning of a row.  This will be
                computed, if not specified, to be the location of the previous
                column plus the length of the previous column.  Most often this
                parameter is not needed.
                The value must be at least 0.
                If unspecified, the default will be -1.
    
* `-f --filler <byte>` _(optional)_

    The trailing filler character to use for a short field.

##### Examples

[[Remove header from file]]

[[Add a header to a file]]



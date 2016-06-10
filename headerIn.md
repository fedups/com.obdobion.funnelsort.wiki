`--headerIn ()` _(optional)_

Column definitions defining the file header layout.  Although no value is required, if you specify one you must specify at        least 1.


#### Parameters

* `-n --name <string>` _(optional)_

    A name for this column / key so that it can be referenced.
    
* `positional <enum>`

    The data type of the key in the file.
                Upper vs lower case matters.
                Possible choices are: String Integer Float BInteger BFloat Date 
                Byte Filler 
    
* `-o --offset <integer>` _(optional)_

    The zero relative offset from the beginning of a row.  This will be
                computed, if not specified, to be the location of the previous
                column plus the length of the previous column.  Most often this
                parameter is not needed.
                The value must be at least 0.
                If unspecified, the default will be -1.
    
* `-l --length <integer>` _(optional)_

    The length of the key in bytes.
                The value must be from 1 to 255 inclusive
                If unspecified, the default will be 255.
    
* `-d --format <string>` _(optional)_

    The parsing format for converting the contents of the key in the
                file to an internal representation. Use Java SimpleDateFormat rules
                for making the format.
                Upper vs lower case matters.

##### Examples

[[Header gets copied to output]]



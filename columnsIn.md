`--columnsIn ()` _(optional)_

Column references defining the input file layout.  Although no value is required, if you specify one you must specify at        least 1.

You might be wondering why there is a need for the --columnsIn parameter, especially if you are just starting and only want to sort a file.  It would seem cumbersome to separately define the columns and then use the [[orderBy]] parameter to indicate that, yes in fact, you want to sort on those columns you just defined.  But when you start using the [[where]], [[formatOut]] and [[stopWhen]] parameters that also use the column names you will see that defining them separately from the [[orderBy]] is better.

It is likely that for common files you will define the columns in a separate file and then simply specify that definition file (using @) each time you are processing the file.  Therefore, the columns are defined once and reused.  Most examples show this technique.

#### Parameters

* `-n --name <string>`
 
    A name for this column / key so that it can be referenced.

* `positional <enum>` 

    The data type of the key in the file.
            Upper vs lower case matters.
            Possible choices are: String Integer Float BInteger BFloat Date Byte Filler

* `-f --field <integer>`  _(optional)_

    If this is a CSV file then use this instead of offset and length.
            The value must be at least 0.  The first field is referenced by 0 (zero).

* `-o --offset <integer>`  _(optional)_

    The zero relative offset from the beginning of a row.  This will be
            computed, if not specified, to be the location of the previous
            column plus the length of the previous column.  Most often this
            parameter is not needed.
            The value must be at least 0.
            If unspecified, the default will be 0.

* `-l --length <integer>`

    The length of the key in bytes.           
The value must be from 1 to 255 inclusive
            If unspecified, the default will be 255.

* `-d --format <string>`  _(optional)_

    The parsing format for converting the contents of the key in the
            file to an internal representation. Use Java SimpleDateFormat rules
            for making the format.
            Upper vs lower case matters.

##### Examples

[[Convert file to upper case]]


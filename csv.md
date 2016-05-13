`--csv ()` _(optional)_

The definition of the CSV file being read as input.  Using this
        indicates that the input is in fact a CSV file and the columns
        parameter must use the --field arguments.

#### Parameters

* `positional <enum>` _(optional)_

    A predefined way to parse the CSV input.  Other parameters may
            override the specifics of this definition.
            Upper vs lower case matters.
            Possible choices are: **Default Excel MySQL RFC4180 TDF**.
            If unspecified, the default will be Default.

* `-h --header` _(optional)_

    Skip over the first line for sorting and just write it to the
            beginning of the output file.

* `-c --commentMarker <byte>` _(optional)_

    Sets the comment start marker of the format to the specified
            character. Note that the comment start character is only recognized
            at the start of a line.

* `-d --delimiter <byte>` _(optional)_

    Sets the delimiter of the format to the specified character.

* `-x --escape <byte>` _(optional)_

    Sets the escape character of the format to the specified character.

* `-e --ignoreEmptyLines` _(optional)_

    Sets the empty line skipping behavior of the format to true.

* `-s --ignoreSurroundingSpaces` _(optional)_

    Sets the trimming behavior of the format to true.

* `-n --nullString <string>` _(optional)_

    Converts strings equal to the given nullString to null when reading
            records.

* `-q --quote <byte>` _(optional)_

    Sets the quoteChar of the format to the specified character.

##### Examples

[[CSV sorted on columns]]

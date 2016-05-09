`-d --duplicate <enum>` _(optional)_

Special handling of duplicate keyed rows.
        Upper vs lower case matters.
        Possible choices are: **FirstOnly LastOnly Reverse Original**.
        If unspecified, the default will be Original.

FirstOnly and LastOnly will potentially remove rows from the output, no duplicates will be left in the file.

Reverse and Original will leave all rows in the output but change their order accordingly.

[[Sort a file keeping the first duplicate]]

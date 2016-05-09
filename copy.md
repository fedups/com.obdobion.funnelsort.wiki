`-c --copy <enum>` _(optional)_

Defines the process that will take place on the input.
        Upper vs lower case matters.
        Possible choices are: **Reverse Original ByKey**.
        If unspecified, the default will be ByKey.

This parameter is to be used when no sort keys are provided.  If you use `--orderBy` then this parameter is assumed to be ByKey and otherwise ignored.

If you specify ByKey then the file will be sorted on the entire contents of each record (again, this is the default.)  Otherwise, the Original and Reverse choices will sort respectively, ascending or descending based on the record number.

##### Examples

[[Copy a file without changing order]]

[[Copy in Reverse Order]]

[[Collate multiple files]]
`-c --copy <enum>` _(optional)_

Defines the process that will take place on the input.
        Upper vs lower case matters.
        Possible choices are: **Reverse Original ByKey**.
        If unspecified, the default will be ByKey.

##### Command

    'c:/Program Files/funnel/examples/data/MyLog.in' --copy reverse

##### Comments

This parameter is to be used when no sort keys are provided.  If you use `--orderBy` then this parameter is assumed to be ByKey and otherwise ignored.

If you specify ByKey then the file will be sorted on the entire contents of each record (again, this is the default.)  Otherwise, the Original and Reverse choices will sort respectively, ascending or descending based on the record number.

##### Try it out

`cmd> funnel @copyReverse.fun`

##### Alternatives

Using abbreviations and defaults.

`cmd> funnel 'c:/Program Files/funnel/examples/data/MyLog.in' -c reverse`

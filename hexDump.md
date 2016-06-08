`--hexDump ()` _(optional)_

Columns that will be shown in hex format.
        Although no value is required, if you specify one you must specify at
        least 1.

Parameters

* `positional <string>`

    A previously defined column name.


##### Comments

See the [[columnsIn]] parameter since it is a prerequisite to using this hexDump parameter.  It is not necessary to actually
specify any columns, in which case the entire row contents will be shown.

##### Output format.

    # 10 @ 330 for 46
    0000  31314443 3131342C 37393020 20202D31  |11DC114,790   -1|
    0016  382E3420 36392C39 39324469 73747269  |8.4 69,992Distri|
    0032  6374206F 6620436F 6C756D62 6961      |ct of Columbia  |

The first line of output explained.

    # <rowNumber> @ <offsetInFile> for <recordsize>

Each additional line is 

    <offsetFromStartOfRow>  <hexDigitsInGroupsOfFour>  |<correspondingPrintableCharacters|

##### Examples

[[Hex dump entire row]]

[[Hex dump specific columns]]
##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
      --copy ORIGINAL
      --where 'recordsize >= 39'
      --hexdump()

##### Comments

This example will select records with lengths of 39 or more and create a hexidecimal dump of the contents of each one.


##### Try it out

`cmd> funnel @hexDumpRow.fun`

##### Sample output

    # 10 @ 330 for 46
    0000  31314443 3131342C 37393020 20202D31  |11DC114,790   -1|
    0016  382E3420 36392C39 39324469 73747269  |8.4 69,992Distri|
    0032  6374206F 6620436F 6C756D62 6961      |ct of Columbia  |



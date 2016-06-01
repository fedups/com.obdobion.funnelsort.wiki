##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
      --columnsIn
        (int --offset  0 --length 1 --name digit) 
        (int --offset 19 --length 7 --name medianHouseholdIncome)
      --orderby(digit)
      --sum(medianhouseholdincome --name sum1) 
      --avg(medianhouseholdincome --name avg1)
      --min(medianhouseholdincome --name min1)
      --max(medianhouseholdincome --name max1)
      --count(--name cnt) 
      --formatOut
        (digit)
        (--size 1)(--equation cnt  --length 2  --format '%2d')
        (--size 1)(--equation sum1 --length 10 --format '% ,10d')
        (--size 1)(--equation avg1 --length 10 --format '% ,10d')
        (--size 1)(--equation min1 --length 10 --format '% ,10d')
        (--size 1)(--equation max1 --length 10 --format '% ,10d')
  
##### Comments

This example sorts all of the data by the first digit on the row.  Since the data has only the numbers 1 - 5 in that position there will be 5 rows written to the output.  In other words,
the unique sort keys will cause the aggregates to be grouped together.

An aggregate (like count) is named with the `--name` parameter, in this case there is `cnt`, `sum1`, `avg1`, `min1` and `max1`.

The `--formatOut` parameters reference the aggregates so that they will be written to the output.  `--formatOut` parameters can specify certain columns for inclusion in the output.  However, as in this example,
the results of an equation (`-e`) are written instead.  Equations must be used to write out the results of an aggregate function for the sole reason that an aggregate is not a column (`--columnsIn`).


##### Try it out

`cmd> funnel @aggregates.fun`

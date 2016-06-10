##### Command

    'c:/Program Files/funnel/examples/data/MyDataWithHeader.in'  
     --columnsIn(--name medianHouseholdIncome --offset 19 --length 7 int) 
     --orderBy(medianHouseholdIncome)
     --headerIn
      (date   -l8 -n RUNDATE -d'yyyyMMdd')
      (filler -l1)
      (string -l4 -n RUNTYPE)
    
##### Comments

The header is a single row at the beginning of a file.  The `headerIn` parameter describes this header row in a very similar way that the data row's columns ([[columnsIn]]) are defined.  In this example the 
header row is `20160608 TEST`.  A date, a filler (unused space in the header), and a run type.

The filler is used as an alternative way of specifying the `offset` of the columns.  Without the `filler` definition the headerIn parameter would have to be like this.

     --headerIn
      (date   -l8 -n RUNDATE -d'yyyyMMdd')
      (string -l4 -n RUNTYPE --offset 9)

A further simplification can be made since none of the header fields are actually used.  Just define the entire header as filler:

    --headerIn (filler)

The header is simply transferred to the output file (in this example, the console), while the remainder of the file is sorted.

##### Try it out

`cmd> funnel @orderWithHeader.fun`

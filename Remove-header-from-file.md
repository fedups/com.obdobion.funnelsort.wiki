##### Command

    'c:/Program Files/funnel/examples/data/MyDataWithHeader.in'  
       --headerIn(filler)
       --headerOut()
 
    
##### Comments

The header is a single row at the beginning of a file.  The [[headerIn]] parameter describes this header row to be `filler`, that means that there is a header but what it is doesn't matter this time.

The `headerOut()` parameter without specifying any columns means that the header is suppressed and not written to the output.

##### Try it out

`cmd> funnel @removeHeader.fun`

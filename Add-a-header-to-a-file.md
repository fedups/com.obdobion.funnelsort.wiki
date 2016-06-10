##### Command

    'c:/Program Files/funnel/examples/data/MyDataVariable.in' 
      --headerOut
       (--equation 'date("today")' --format '%tF' --length 10)
       (--length 10 --filler '*')
       (--equation '"EXAMPLE addHeader.fun"' --length 21)
    
##### Comments

There is no header in the input file.  But the `--headerOut` parameter causes one to be written to the output file.  The header is constructed from three output parameters.  The first is an
equation that returns the current date.  The second is a field of 10 asterisks.  And the last field is a simple literal.  Literals are handled via equations.  The result of an equation that 
has a simple literal is the literal itself.

Other date formats can be found in the [JavaDoc for Formatter](https://docs.oracle.com/javase/7/docs/api/java/util/Formatter.html).

##### Try it out

`cmd> funnel @addHeader.fun`

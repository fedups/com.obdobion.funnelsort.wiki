`-r --replace` _(optional)_

Overwrite the input file with the results.  --[[outputfilename]] is not
        required with this parameter.  --[[outputfilename]] is assumed.

There three possibilities for where the output will be written.

* The console. (ex: `funnel myFile.txt`)
* The input file is rewritten with the sorted output. (ex: `funnel myFile.txt -r`)
* A new file is written with the sorted output. (ex: `funnel myFile.txt -o mySortedFile.txt`)

The `--replace` parameter is how you tell funnel sort to overwrite (replace) the input file.

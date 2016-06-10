All examples are also provided as files in the installation directory under the "examples" folder.  Each page listed below will show how the example works and then show you how to run the example using the provided files.  In most cases this will be in the format of `funnel @example.fun`.  Remember that funnel can accept its parameters from a file when that file name is preceded with `@`, in this case it was the example.fun file that contains the sort parameters.  The parameters in the example.fun file could just as well been typed on the command line, but are provided as command files to make them as easy as possible to run.

The examples showcase a specific feature only.  It will most likely be the case that you would combine more than one example in order to piece together a sort that you are in need of.

The input data to these examples is a small set of reused files.  They can be found in the installation directory folder of examples/data.

1. [[MyDataVariable.in]]
2. [[MyDataVariable1.in]]
3. [[MyDataVariable2.in]]
4. [[MyDataCSV.in]]
5. [[MyDataFixed.in]]
6. [[MyLog.in]]
7. [[MyDataWithHeader.in]]

There is also a set of files that define these input files (*.def).  They can be found in the installation directory folder of examples.  These definition files are used in examples with the @ indicator.  @filename lets you put commonly used commands in a file and reference them in future sorts.

1. [[MyDataVariable.def]]
2. [[MyDataCSV.def]]
3. [[MyDataFixed.def]]
4. [[MyLog.def]]
5. [[MyDataWithHeader.def]]

Notice that although there are 3 variable data files (MyDataVariable*) there is only one definition.  That is because the format of the all of the variable files are the same and a single definition file serves all 3.

##### Sorted list of all the examples

_The documentation for each command also links to a subset of these same examples._

[[Add a header to a file]]

[[Aggregates]]

[[Average Records Per Second]]

[[Change the end of record delimiter to a word]]

[[Convert file to upper case]]

[[Convert from fixed to variable length file]]

[[Convert from variable to fixed length file]]

[[Copy a file without changing order]]

[[Copy in Reverse Order]]

[[Count the number of sort jobs in the log]]

[[Creating a new file]]

[[CSV sorted on columns]]

[[DOS to UNIX conversion]]

[[Format with 2 columns]]

[[Format with computed column]]

[[Format a date/time]]

[[Format with filler]]

[[Format with a formatted number]]

[[Header gets copied to output]]

[[Hex dump entire row]]

[[Hex dump specific columns]]

[[Order by a Descending Date Key]]

[[Order by a Floating Point Number Key]]

[[Order by an Absolute Value Integer Key]]

[[Order by an Integer Key]]

[[Order Multiple Keys]]

[[Order One Key Ascending]]

[[Remove header from file]]

[[Select rows where condition is true]]

[[Select rows using pattern matching]]

[[Sort a file keeping the first duplicate]]

[[Sorting a file to standard out (console)]]

[[Sorting multiple files in a single run]]

[[Sorting multiple files into a single output file (merging)]]

[[Sorting piped-input]]

[[Stop reading input at a record number]]

[[Stop reading input at a timestamp]]

[[Wildcards in the input file specification]]

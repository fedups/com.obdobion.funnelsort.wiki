Change the log4j.xml file to debug.

    <category name="com.obdobion">
        <priority value="debug" />
    </category>

    2016-05-13 13:41:04,516 INFO  () ================ BEGIN ===================
    2016-05-13 13:41:04,517 DEBUG () Funnel 1.5.13
    2016-05-13 13:41:04,545 INFO  () commandline: @orderByDescDate.fun
    2016-05-13 13:41:04,545 DEBUG () JVM: line.separator=13 10
    2016-05-13 13:41:04,545 DEBUG () Java version: 1.8.0_92
    2016-05-13 13:41:04,545 DEBUG () maximum column length is 255
    2016-05-13 13:41:04,546 DEBUG () maximum string key length is 255
    2016-05-13 13:41:04,546 DEBUG () maximum output record length is 4096
    2016-05-13 13:41:04,546 DEBUG () column "logTime" length set to 23 because of format
    2016-05-13 13:41:04,549 INFO  () inputFilename = c:\Program Files\funnel\examples\data\MyLog.in
    2016-05-13 13:41:04,549 INFO  () output is SYSOUT
    2016-05-13 13:41:04,549 DEBUG () work files are cached in memory
    2016-05-13 13:41:04,549 DEBUG () End of line delimeter in: cr(13) lf(10), out: cr(13) lf(10)
    2016-05-13 13:41:04,549 DEBUG () power   = 16
    2016-05-13 13:41:04,549 INFO  () dups    = Original
    2016-05-13 13:41:04,549 DEBUG () col "logTime" Date offset 0 length 23 format yyyy-MM-dd HH:mm:ss,SSS
    2016-05-13 13:41:04,549 DEBUG () key 1 logTime DESC
    2016-05-13 13:41:04,550 DEBUG () variable length file provider activated
    2016-05-13 13:41:04,551 DEBUG () 8192 byte array size for rows.  This is an arbitrary upper limit.
    2016-05-13 13:41:04,552 DEBUG () writing SYSOUT
    2016-05-13 13:41:04,552 DEBUG () write buffer size is 32768 bytes
    2016-05-13 13:41:04,552 DEBUG () variable length sysout publisher activated
    2016-05-13 13:41:04,552 DEBUG () ============= INITIALIZED ================
    2016-05-13 13:41:04,553 DEBUG () buffer size is 32768 bytes
    2016-05-13 13:41:04,572 DEBUG () 23 rows obtained from MyLog.in
    2016-05-13 13:41:04,572 DEBUG () loaded c:\Program Files\funnel\examples\data\MyLog.in
    2016-05-13 13:41:04,587 DEBUG () 828 bytes used in work area
    2016-05-13 13:41:04,587 DEBUG () pass(1) init(12ms) io(23ms) rows(23) phases(1)
    2016-05-13 13:41:04,592 DEBUG () rereading original input source c:\Program Files\funnel\examples\data\MyLog.in
    2016-05-13 13:41:04,600 DEBUG () releasing original input source c:\Program Files\funnel\examples\data\MyLog.in
    2016-05-13 13:41:04,600 DEBUG () 8 duplicate rows
    2016-05-13 13:41:04,600 DEBUG () 23 rows written
    2016-05-13 13:41:04,600 DEBUG () closing SYSOUT
    2016-05-13 13:41:04,600 DEBUG () pass(2) init(6ms) io(7ms) segments(1) phases(1)
    2016-05-13 13:41:04,600 DEBUG () perRow(571598 nano) rowsPerSecond(1749)
    2016-05-13 13:41:04,600 DEBUG () Average comparison count per input row: 4.  Total comparisons = 110
    2016-05-13 13:41:04,600 INFO  () Counters input(23) selected(23) duplicates(8) output(23)
    2016-05-13 13:41:04,601 DEBUG () 65535 funnel nodes, 32768 rows per phase
    2016-05-13 13:41:04,601 DEBUG () 21 source proxies cached in core
    2016-05-13 13:41:04,601 DEBUG () 8 available processors
    2016-05-13 13:41:04,601 DEBUG () memory used 11,495,672 free 245,929,736 total 257,425,408 max 3,797,417,984
    2016-05-13 13:41:04,601 INFO  () ================= END ====================

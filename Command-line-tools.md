```
java -jar marc4j-2.8.3.jar <command> <options> inputfile.mrc
```

Commands:

* marcdiff (org.marc4j.util.MarcDiff)
* `getrecord`: extract record(s) from a file of binary MARC records (org.marc4j.util.RawRecordReader)
* `getids`: extract only the ids from a file of binary MARC records (org.marc4j.util.RawRecordReader) "-id"
* marcsort (org.marc4j.util.MarcSorter)
* marcupdate (org.marc4j.util.MarcMerger)
* printrecord (org.marc4j.util.RecordIODriver) "-convert", "text"
* to_xml (org.marc4j.util.RecordIODriver) "-convert", "xml"
* to_utf8 (org.marc4j.util.RecordIODriver) "-convert", "utf8"
* marcbreaker (org.marc4j.util.RecordIODriver) "-convert", "mrk8"
* to_marc8 (org.marc4j.util.RecordIODriver) "-convert", "marc8"
* marcsplit (org.marc4j.util.SplitFile)
* marcpatcher (org.marc4j.util.MarcPatcher)
* mergesummary (org.marc4j.util.MergeSummaryHoldings)

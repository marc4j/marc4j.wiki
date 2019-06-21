```
java -jar marc4j-2.8.3.jar <command> <options> inputfile.mrc
```

Commands:

* `marcdiff`: compare to files of MARC records showing the differences (org.marc4j.util.MarcDiff)
* `getrecord`: extract record(s) from a file of binary MARC records (org.marc4j.util.RawRecordReader)
* `getids`: extract only the ids from a file of binary MARC records (org.marc4j.util.RawRecordReader) "-id"
* `marcsort`: sort a file of binary MARC records based on the control numbers (org.marc4j.util.MarcSorter)
* `marcupdate`: merge a set of changes (add, edits and deletes) into a file of binary MARC records (org.marc4j.util.MarcMerger)
* `printrecord`: read records and print them in a human readable form (org.marc4j.util.RecordIODriver) "-convert", "text"
* `to_xml`: convert records into MARCXML (org.marc4j.util.RecordIODriver) "-convert", "xml"
* `to_utf8`: convert records into binary MARC records using the UTF8 character encoding (org.marc4j.util.RecordIODriver) "-convert", "utf8"
* `marcbreaker`: convert records into MarcEdit ASCII encoding (using the UTF8 character encoding) (org.marc4j.util.RecordIODriver) "-convert", "mrk8"
* `to_marc8`: convert records into binary MARC records using the MARC8 character encoding (org.marc4j.util.RecordIODriver) "-convert", "marc8"
* `marcsplit`: split a file of binary MARC records into smaller chunks (org.marc4j.util.SplitFile)
* `marcpatcher`: patch the location fields in a MARC record (org.marc4j.util.MarcPatcher)
* `mergesummary`: merge summary holdings into the corresponding MARC record (org.marc4j.util.MergeSummaryHoldings)

## marcdiff

```
java -jar marc4j-2.8.3.jar marcdiff  [-options] <file1.mrc> <file2.mrc>
```

* `-v` Write verbose output
* `-mrc` Write out binary MARC records that are different from one file to the other
* `-mrc1` Write out binary MARC records from the first file only that are new or different from the corresponding record in file 2
* `-mrc2` Write out binary MARC records from the second file only that are new or different from the corresponding record in file 1
* `-color:<color>`
* `-nc` Simply compare files based on the position of binary MARC records, rather than checking for correspondence of record ids
* `-cnt` Simply count the differences between the files without showing them
* `-usage` print help

## getrecord

```
java -jar marc4j-2.8.3.jar getrecord [options] inputfile.mrc
```

* `-skip <num>` the number of records to skip over without processing (default 0)
* `-num <num>` the number of records to process (default all of them)
* `-nomerge` disable the automatic merging of subsequent records that have the same id
* `-id` instead of outputting the record data, only output the id of the records
* `-h <pattern>` a regex specifying field tags. Only those records that have one of the specified field tag(s) will be returned.
* `<pattern>` a regex specifying record ids. Only those records whose id matches the pattern will be returned
* `<filename.txt>` the name of a file containing records ids, (one per line). Only those records whose id matches one of the ids in that file will be returned

## getids

Alias for getrecord with `-id` parameter.

## marcsort

```
java -jar marc4j-2.8.3.jar marcsort [-options] inputfile.mrc
```

* `-v` write verbose output
* `-c` Merely check whether a file is sorted or not
* `-q` In conjunction with -c check whether the file is sorted, but don't generate any output, just set the return code (0 = sorted) (-1 = not sorted)
* `-usage` this message

## marcupdate

* `-v` verbose
* `-vv` very verbose
* `-min [record ID]`
* `-max [record ID]`
* `-new [new records output file]`
* * `[...].del` If set, it deletes records instead of merge

## printrecord

Alias of getrecord with `-convert text` parameter

## to_xml, to_utf8, to_marc8

```
java -jar marc4j-2.8.3.jar <to_xml|to_utf8|to_marc8> [options] <inputfile.mrc|inputfile.xml|inputfile.json>
```

* `-convert <format>` Produce output in the specified format. Valid formats are: xml, json, utf8, marc8, mrk8, ncr, text
* `-encoding <inputFile encoding>` expected character encoding of input file
* `-normalize` perform Unicode normalization
* `-combine` combine consecutive that have the same record id
* `-errors` only output records that are flagged as containing errors
* `-noerrors` only output records that are NOT flagged as containing errors
* `-delete <fields>` a colon-spearated list of fields/subfields to delete from the records that are read
* `-edit <file.properties>` apply all the edits specified in the file <file.properties> to the records
* `-matches <pattern>` only output records that match the specified pattern
* `-notmatches <pattern>` only output records that do not match the specified pattern
* `-out <file>` Output to <file> instead of stdout
* `-help <option>` more verbose help message about the specified option
* `-usage` = this message

## marcbreaker

Alias of getrecord with `-convert mrk8` parameter

## marcsplit

```
java -jar marc4j-2.8.3.jar marcsplit [-options] inputfile.mrc
```

* `-help` print this message
* `-count <num>` max number of records in an output file (default: 100)
* `-out` basename for output files (default: ouput)
* `-usage` print usage info (same as `-help`)

## marcpatcher

## mergesummary

```
java -jar marc4j-2.8.3.jar mergesummary [-options] -s marcMhldFile.mrc marcBibsFile.mrc
```

* `-v` verbose
* `-v` very verbose
* `-a` write the bib record to stdout even if it wasn't changed
* `-s` the name of the file containing MARC MHLD records

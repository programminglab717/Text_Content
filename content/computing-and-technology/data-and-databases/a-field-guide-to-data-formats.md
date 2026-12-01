# A Field Guide to Data Formats

Open almost any file in a plain text editor and one of two things happens. Either you see something legible, rows of values separated by commas, angle-bracketed tags, curly braces and quoted keys, or you see a scramble of odd symbols interrupted by the occasional recognizable word. The first kind is a text format, written to be read by people as well as programs. The second is a binary format, written for machines alone. Between them lies a menagerie of conventions, each born to solve a particular problem in a particular era, and each carrying the habits of its birthplace into every system that uses it.

This guide describes the most common species, how to recognize them, what they are good for, and where they bite.

## Delimited Text: CSV and Its Cousins

The comma-separated values file is the oldest and most universal format for tabular data. Each line is a record; within a line, fields are separated by commas. Almost every spreadsheet, database, and analysis tool can read and write it, which makes it the lingua franca of data exchange between systems that share nothing else.

Its simplicity is deceptive. What happens when a field contains a comma? The common convention wraps such fields in double quotes. What happens when a field contains a double quote? The convention doubles it. What about a line break inside a field? Quoting again, which means a single record can span several physical lines and a naive program that reads one line at a time will break. A specification describing these rules was published as an informational RFC in 2005, decades after the format was in wide use, and it documented common practice rather than imposing it. Many files in the wild follow different rules, or none.

CSV also has no notion of types. Every value is text. Whether "007" is a number or a code with a meaningful leading zero, whether "1/2/2023" is a date and in which convention, whether an empty field means null or an empty string, all of this is left to the reader to guess. Spreadsheet programs guess aggressively, which is how ZIP codes lose their leading zeros and long account numbers become rounded scientific notation. There is no standard way to declare the character encoding, either, and a file produced on one system in one encoding often turns accented names into gibberish on another. Variants that separate fields with tabs or semicolons avoid some quoting headaches, the semicolon version being common in countries where the comma serves as the decimal separator.

Recognize it by: rows of values with a consistent separator and, usually, a header line. Use it for: simple tables moving between tools that agree on conventions. Beware: types, encodings, embedded separators, and anything nested.

## Markup and Trees: XML

The Extensible Markup Language, standardized by the World Wide Web Consortium in 1998, descends from SGML, a document markup system used in publishing and government. XML represents data as a tree of nested elements, each delimited by opening and closing tags, optionally carrying attributes. It was designed for documents, where text and structure intermingle, and it handles that case well: a paragraph containing emphasized words and a footnote reference is natural in XML and awkward in almost anything else.

Around the turn of the millennium, XML became the default for nearly everything: configuration files, web service messages, office document formats, financial reporting, publishing pipelines. An extensive ecosystem grew around it. Schema languages define which elements may appear where and with what types. Namespaces allow vocabularies from different sources to be mixed without name collisions. XPath and XSLT query and transform trees. These tools are powerful, and in domains with long-lived, rigorously defined documents, such as legal texts, technical manuals, and the internal structure of common office file formats, XML remains firmly established.

For everyday data exchange between programs, though, many developers found XML verbose and its tooling heavy. A simple list of names and ages required far more markup than data, and the distinction between attributes and child elements invited endless debate about which to use.

Recognize it by: angle brackets, closing tags, and often a declaration line at the top. Use it for: documents, mixed content, and domains with established schemas. Beware: verbosity, and parsers that by default resolve external references, which have been a recurring source of security vulnerabilities.

## Objects in Text: JSON and YAML

JavaScript Object Notation emerged in the early 2000s, popularized by Douglas Crockford, who noticed that the syntax JavaScript already used for writing literal objects and arrays made a perfectly good data format. JSON has only a handful of types: objects mapping string keys to values, arrays, strings, numbers, true, false, and null. That small vocabulary maps directly onto the data structures of almost every programming language, which made JSON effortless to produce and consume. As web applications began exchanging data with servers in the background, JSON displaced XML as the default format of web APIs.

Its minimalism has edges. There are no comments, which frustrates people writing configuration files by hand. There is no date type, so dates travel as strings in whatever format the sender chose. Numbers have no specified precision, and many parsers read them as double-precision floating point, so very large integers such as some database identifiers can silently lose their last digits. Duplicate keys are permitted by the grammar with behavior left undefined.

YAML aims at the same data model with a syntax designed for people: indentation instead of braces, minimal quoting, comments allowed. It became the favored format for configuration in many deployment and automation tools. Its friendliness comes at the cost of a complex specification with surprising behaviors. In older versions of the specification, an unquoted "no" was read as the boolean false, so a list of country codes containing Norway's "NO" could quietly turn into a list containing false. Indentation errors produce valid but different structures rather than errors.

Recognize JSON by: braces, brackets, and quoted keys followed by colons. Recognize YAML by: indented key-colon pairs and hyphens for list items. Use them for: API payloads, configuration, and small nested records. Beware: large integers, dates, and YAML's implicit typing.

## Binary Records: Protocol Buffers, Avro, and Friends

When programs exchange very large numbers of messages, parsing text becomes a measurable cost, and sending field names with every record wastes bandwidth. Binary serialization formats address both. Protocol Buffers, developed at Google and later released publicly, require a schema file declaring each message type and its fields, each tagged with a number. Encoded messages contain field numbers and compactly encoded values rather than names. Code generators produce classes in many languages for reading and writing these messages.

The field numbers enable a crucial property: schema evolution. A newer program can add fields, and an older program reading its messages will skip the unfamiliar numbers. An older program's messages will lack the new fields, and a newer reader will use defaults. As long as developers follow rules, never reusing a field number for a different meaning, systems can be upgraded piece by piece without coordinating a simultaneous switch. Apache Avro takes a different approach, storing or transmitting the writer's schema alongside the data so that a reader can resolve differences between the schema it expects and the one actually used.

Recognize them by: unreadable bytes, and somewhere nearby, a schema file. Use them for: high-volume messaging between services and durable records that will outlive several versions of the code. Beware: losing the schema, without which the bytes are nearly meaningless.

## Columns at Rest: Parquet and ORC

Analytical data has different needs. A file holding a billion rows of sales is typically queried for a few columns at a time, filtered on a few others. Columnar file formats such as Apache Parquet and ORC store each column's values together, in chunks, with encodings suited to the column's contents and compression applied on top. Each chunk carries statistics such as its minimum and maximum values, so a query looking for sales in March can skip every chunk whose date range excludes March without reading it.

These formats became the backbone of data lakes, since they let query engines read only what they need from cheap object storage. They are poorly suited to appending one record at a time or updating individual rows, which is why table layers have grown up on top of them to manage changes as batches of new files.

Recognize them by: binary files in a directory structure often partitioned by date or category. Use them for: large analytical datasets. Beware: the many small files produced by frequent writes, which can cripple query performance.

## Under Everything: Characters and Bytes

Every text format above rests on a decision about how characters become bytes, and for most of computing history there was no single answer. ASCII covered unaccented English letters, digits, and punctuation in seven bits. Dozens of incompatible extensions covered other alphabets. Unicode eventually assigned a number to every character in the world's writing systems, and UTF-8, designed by Ken Thompson and Rob Pike in the early 1990s, encoded those numbers in a way that left ASCII text unchanged and used multiple bytes only for other characters. UTF-8 now dominates the web, and choosing it explicitly is the single simplest way to avoid a whole category of data corruption.

Binary formats face a parallel question about numbers: whether multi-byte integers store their most significant byte first or last. Processors disagree, and formats must specify an order, or the same four bytes will mean wildly different values on different machines. It is a small detail, and it has broken more file readers than anyone could count.

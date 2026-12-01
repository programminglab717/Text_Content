# A Practical Guide to Cleaning Messy Data

The file arrives as an export from a system nobody on your team has ever logged into. It has forty-one columns, three of which are named "Notes." The dates in one column are written four different ways. A field labeled "Age" contains, among ordinary numbers, the values 0, 999, "unknown," and a single entry reading "42 (approx)." There are two customers named "Acme Corp" and one named "ACME Corporation," and you suspect all three are the same company. Somewhere in row eighteen thousand, a line break inside a text field has split one record across two rows, shifting every subsequent column one place to the left until the end of that record.

This is ordinary. Anyone who works with real data spends a large share of their time in this state, and the work of getting out of it, called data cleaning, wrangling, or preparation, is rarely taught with the seriousness it deserves. What follows is a practical approach, built less around specific tools than around habits that keep the work honest.

## First, Look Without Touching

The instinct on opening a messy file is to start fixing things. Resist it. The first pass should be pure observation, and it should produce notes rather than changes.

Begin with shape. How many rows and columns are there, and does that match what the source claims? Does every row have the same number of fields? A row count that is slightly off often reveals embedded delimiters or line breaks. Then go column by column. For each, find the type the values appear to be, the number of missing or blank entries, the number of distinct values, and the most common values. For numeric columns, look at the minimum, maximum, and a few percentiles. For text columns, look at the length distribution and sample values from the beginning, middle, and end of the file, because problems often cluster in records created at a particular time or by a particular process.

Pay special attention to the most frequent values. A column of phone numbers in which one number appears thousands of times is telling you something, perhaps that a default value was entered whenever the real one was unknown. A date of January 1, 1900 appearing repeatedly is almost certainly a placeholder for "no date," inherited from a system that could not store an empty date. Ages of 999, ZIP codes of 00000, and emails like "none@none.com" belong to the same family. These sentinel values are worse than blanks because they look like data.

## Keep the Raw, Script the Rest

The single most important rule of data cleaning is never to modify the original file. Store it somewhere it cannot be overwritten, and treat every cleaning step as a transformation from raw input to cleaned output. Ideally those transformations live in a script or a sequence of recorded steps rather than in manual edits. When you discover a mistake in step seven, you want to fix step seven and rerun everything, not try to remember which cells you changed by hand last Tuesday.

Scripting also creates documentation for free. A colleague, an auditor, or your future self can read the script and see exactly what was done to the data. Manual cleaning in a spreadsheet leaves no trail, and the cleaned file becomes an artifact whose provenance nobody can reconstruct.

A useful companion to the script is a short log of decisions. When you choose to treat "N/A," "n/a," "NA," and "-" as missing, write that down. When you decide that a negative quantity represents a return rather than an error, write that down too, along with how you know. Many cleaning choices are judgment calls, and recording them makes the judgment visible.

## Common Repairs

Most cleaning work falls into a handful of categories, and knowing them in advance speeds things up.

Types come first. Numbers stored as text, often because of thousands separators, currency symbols, or stray spaces, must be converted, and the conversion will fail on some values, which is useful, because the failures are a list of rows needing attention. Dates are the classic nightmare. A value like 03/04/2021 means March 4 in some countries and April 3 in others, and no amount of cleverness can resolve it from the value alone; you need to know the source's convention, and if the file mixes sources, you may need to infer the convention per source from values where the day exceeds twelve. Time zones are a second layer of the same problem.

Text needs normalization. Leading and trailing whitespace, inconsistent capitalization, different Unicode representations of the same accented character, curly quotes versus straight quotes, and non-breaking spaces masquerading as ordinary ones all cause values that look identical to compare as different. Categorical columns benefit from a frequency table of distinct values after normalization, which usually reveals variants like "Calif.," "CA," and "California" that should be mapped to a single code.

Character encoding deserves its own check before any of this. A file written in one encoding and read as another produces garbled sequences in place of accented letters, so that a café becomes a string of odd symbols, and once those garbled values have been saved back out, the damage can be hard to reverse. If names from one region look corrupted while others look fine, suspect encoding before suspecting the people who typed them.

Missing data requires a decision about meaning before a decision about treatment. A blank might mean the value was never collected, was not applicable, was zero, or was lost in an export. These are different situations. Dropping rows with missing values can bias an analysis if the missingness is related to what you are studying, for instance if lower-income respondents are more likely to skip an income question. Filling gaps with an average or a model's prediction can be reasonable, but it should be flagged, ideally with an indicator column recording which values were imputed.

## Duplicates and the Identity Problem

Exact duplicates, rows identical in every field, are easy to find and usually easy to remove, though it is worth asking why they exist; a system that writes every record twice may also be doing other odd things. The harder problem is deciding when two different-looking records refer to the same real-world entity.

This is called record linkage, entity resolution, or deduplication, and it has a long history, going back to efforts to link birth, marriage, and death records in population registers. The basic approach is to compare candidate pairs on several fields, compute a similarity score for each field, and combine the scores into an overall judgment. String similarity measures capture typos and abbreviations; phonetic encodings catch names spelled differently but pronounced alike; normalized addresses and phone numbers provide strong evidence when they match. Because comparing every record to every other is quadratic and quickly infeasible, practical systems first group records into blocks, such as all records sharing a postal code, and compare only within blocks.

No threshold will be perfect. Set it loosely and you merge different people who happen to share a common name. Set it tightly and the same company stays split across three records. A sensible workflow automatically accepts high-confidence matches, automatically rejects clear non-matches, and sends the uncertain middle to a human for review. Keep a mapping from original records to resolved entities rather than destroying the originals, so a bad merge can be undone.

## Outliers Are Questions, Not Errors

An age of 142 is almost certainly wrong. A transaction of four million dollars in a file of grocery purchases is almost certainly wrong. A transaction of four million dollars in a file of corporate wire transfers may be perfectly normal. Outliers should be investigated rather than automatically deleted, because they fall into at least three groups: errors in entry or conversion, legitimate but rare events, and signs that the data contains a population you did not expect.

Unit mix-ups are a frequent cause. Weights recorded in pounds by one clinic and kilograms by another, distances in miles and kilometers, prices in cents and dollars, all produce clusters of values offset by a constant factor. Plotting a histogram often reveals them as a second hump. When you find such a pattern, the fix belongs in the script with a note explaining the evidence.

## Validate the Result

Cleaning is finished not when the data looks tidy but when it passes checks you have written down. Row counts should reconcile: so many rows in, so many removed as duplicates, so many dropped for stated reasons, so many out. Totals that can be compared against an independent source, such as monthly revenue reported in a finance system, should match or differ by an explained amount. Constraints that ought to hold, such as every order having a customer, dates falling within a plausible range, and percentages summing to a hundred, should be tested automatically, so that when next month's file arrives with a new problem, the script complains instead of quietly passing it through.

The point of all this care is not perfection, which messy data never allows. It is that someone relying on your results can understand what was done, check it, and disagree with a specific decision rather than with the whole thing. Clean data is less a state than an argument, and the cleaning script is the argument written out in full.

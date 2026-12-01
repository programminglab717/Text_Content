# Metadata and the Information Around Information

A photograph taken on a phone appears, on screen, to be just a picture: a child on a beach, a dog asleep on a rug. But the file carries much more than pixels. Embedded in it, invisibly, are the make and model of the phone, the exposure settings, the date and time to the second, often the orientation in which the phone was held, and, unless the owner has switched it off, the latitude and longitude at which it was taken. Post that photo online without stripping these details, and a stranger may be able to find the beach, or the rug. People who have learned this the hard way include ordinary families and, on at least one well-publicized occasion, a fugitive whose location was revealed through a photo published by journalists.

This hidden layer is metadata, a word usually defined as "data about data." The definition is accurate but undersells the subject. Metadata is how information gets found, interpreted, trusted, and governed. It is also, increasingly, how people get watched. It is an old idea with deep roots in libraries and archives, and its importance has grown in step with the volume of everything else.

## The Card Catalog as a Database

Long before computers, librarians faced the problem of finding one book among hundreds of thousands. The book itself could not help; it sat on a shelf in one place. What could help was a description of the book, recorded on a card and filed in several places at once: under the author's name, under the title, under each subject heading. The card catalog was a set of indexes into a collection, and the card was metadata in its purest form, a structured surrogate standing in for the thing itself.

Library cataloging developed elaborate rules for these descriptions. How should a name be recorded when an author published under several spellings? Which subject headings, from which controlled list, should apply? What counts as a new edition versus a reprint? These questions sound pedantic, but they determine whether two people searching for the same thing find the same results. A controlled vocabulary, in which every book about heart attacks is filed under one agreed heading rather than under "heart attack," "myocardial infarction," and "cardiac arrest" at the cataloger's whim, is a solution to the same problem that search engines and data teams still wrestle with.

In the 1960s the Library of Congress, through a project led by the computer programmer and systems analyst Henriette Avram, developed a machine-readable cataloging format known as MARC. It turned catalog cards into structured electronic records with numbered fields for author, title, publisher, subjects, and much more. MARC made it possible for libraries to share catalog records, so that a book cataloged once could be described identically in thousands of libraries, and it underpinned the shared library databases that followed.

## Three Kinds of Description

It is useful to distinguish roughly three kinds of metadata, though the lines blur in practice.

Descriptive metadata tells you what something is and helps you find it: title, creator, subject, date, keywords, a summary. When the web was young and finding things on it was a growing problem, a group of librarians and technologists met at a workshop in Dublin, Ohio, in the mid-1990s and proposed a small, simple set of descriptive elements that anyone could use for any resource. The result, called Dublin Core, defined fifteen elements including title, creator, subject, description, date, format, and rights. Its modesty was its strength; it was easy enough for non-specialists to apply and general enough to cover everything from web pages to museum objects.

Structural metadata tells you how something is put together: the order of pages in a scanned book, the chapters in a video, the tables in a database and how they relate, the columns in a file and their types. A database's system catalog, which records every table, column, index, and constraint, is structural metadata, and the database cannot function without it.

Administrative metadata tells you how to manage something: who created it, when it was last changed and by whom, who may access it, how long it must be retained, what rights restrict its use, and where it came from. That last element, provenance, has become especially prominent. Knowing that a figure in a report was derived from a particular table, which was loaded from a particular source on a particular date by a particular pipeline, is what allows an organization to trust the figure, or to trace and fix it when it turns out to be wrong.

## Data That Cannot Be Read Without It

Some data is useless without metadata, a point easy to miss because the metadata is usually close at hand. A column of numbers labeled "temp" means nothing until you know whether it is Celsius or Fahrenheit, whether it was measured indoors or out, at what height, with what instrument, and whether missing readings were recorded as blanks or as zeros. Scientists who reuse other researchers' datasets often find that the most valuable and most frequently absent part of the dataset is the documentation explaining exactly what each field means and how it was collected.

The same problem afflicts organizations. A company may have several tables containing something called "revenue," computed under different rules by different departments, and analysts may unknowingly combine them. Data catalogs, business glossaries, and lineage tools have become a sizable category of enterprise software because of this. They exist to answer, at scale, the questions a librarian would ask: what is this, where did it come from, what does it mean, who is responsible for it, and can I use it?

## When the Envelope Says More Than the Letter

Metadata's power to describe is also a power to reveal. A telephone call's content may be private, but the record of the call, which number called which, when, for how long, and from what location, can expose a great deal. Calls to a particular clinic, a pattern of late-night contact with one number, regular visits to a place of worship: such details, aggregated over months, sketch a person's health, relationships, and beliefs without a single word of conversation being heard.

This became a matter of intense public debate after 2013, when documents disclosed by Edward Snowden showed that the United States National Security Agency had been collecting the call records of very large numbers of Americans in bulk. Defenders of the program argued that it collected "only metadata." Critics, including privacy researchers who demonstrated how revealing such records could be, argued that the distinction between content and metadata had become far less protective than it sounded. Courts and legislatures in several countries have since grappled with how to treat such records, and the argument is far from settled.

Ordinary software leaks metadata constantly. Documents carry the names of their authors and sometimes their revision histories. Emails carry headers listing every server they passed through. Websites and apps record device characteristics, timestamps, and locations. Each detail is innocent on its own, and each becomes informative when combined with others.

## Keeping It Honest

The difficulty with metadata is that it is maintained separately from the thing it describes, and so the two drift apart. A file is edited but its description is not. A column's meaning changes but its documentation keeps the old definition. A tag applied hastily on upload becomes the only way anyone can find a photograph for years afterward. The most reliable metadata tends to be captured automatically at the moment of creation, as a camera records its settings, or enforced by the system that uses it, as a database refuses to accept a value that violates its declared column type. The least reliable depends on someone remembering to fill in a form.

Metadata is also never neutral. Every classification scheme reflects the priorities of those who designed it. Library subject headings have been revised repeatedly as terms once considered standard came to be seen as outdated or offensive. A business glossary encodes one department's definition of a customer over another's. Choosing what to record and how to name it is a decision about what matters, made in advance for everyone who will later search, filter, and count.

That is perhaps the clearest way to see what metadata is. It is the part of information that someone decided to make explicit, so that the rest could be found and understood without being read in full. The decision is rarely visible, and it is almost always consequential.

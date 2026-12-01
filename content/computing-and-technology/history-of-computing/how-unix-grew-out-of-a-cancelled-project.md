# How Unix Grew Out of a Cancelled Project

In 1969 Bell Telephone Laboratories pulled out of a joint project with MIT and General Electric to build an operating system called Multics. Multics was ambitious: a time-sharing system that would serve many users at once, reliably and securely, as a kind of computing utility. It was also late, large, and expensive, and Bell Labs management decided it was not going to deliver what the company needed on any reasonable schedule. The researchers who had been working on it went back to their own departments without a shared computer of the kind they had grown used to.

One of them, Ken Thompson, found an underused DEC PDP-7 minicomputer in a corner of the building. It was small and already somewhat dated, but it had a good graphics display, and Thompson had written a game called Space Travel, a simulation of the solar system in which the player piloted a ship among the planets, that he wanted to run on it. To make the machine usable, he started writing the pieces of an operating system: a file system, a way to run programs, a simple shell, an editor, an assembler. Over a few weeks in the summer of 1969, by his own later account roughly one week per component, the outline of a new system emerged.

## Small on Purpose

Dennis Ritchie joined Thompson early, along with a small circle of colleagues including Doug McIlroy, Joe Ossanna, and Brian Kernighan. Someone, usually credited as Kernighan, gave the system a name that was a pun on Multics: Unics, a single-user version of a many-user system, later respelled Unix. The joke described the approach. Where Multics tried to do everything, Unix would do a few things simply and well.

The file system was the heart of it. Files were simply sequences of bytes, with no internal structure imposed by the operating system. Programs could interpret them however they liked. Files were arranged in a hierarchy of directories. Devices such as terminals and disks appeared in the file system too, so that a program could write to a terminal using the same operations it used to write to a file. The idea that nearly everything could be treated as a file gave Unix a striking uniformity.

The team needed better hardware, and to get it they made a deal. Bell Labs' patent department needed a system for preparing patent applications, which involved a great deal of carefully formatted text. The Unix group proposed to provide one on a new PDP-11, and management agreed to buy the machine. Unix was moved to the PDP-11 in the early 1970s, and the text formatting programs written for the patent department, later developed into the typesetting system troff, made it genuinely useful to people outside the research group. Much of the early Unix manual was itself typeset with these tools.

## Pipes and Small Tools

Doug McIlroy had long argued that programs should be connectable, like segments of garden hose, so that the output of one could flow directly into the input of the next. In 1973 Thompson implemented the idea, reportedly in a single burst of work, as the pipe. On the command line, a vertical bar between two commands connected them. A program that listed files could feed a program that searched for a pattern, which could feed a program that counted lines.

Pipes changed how people wrote software for Unix. If programs could be combined freely, each program could be small and do one job. Instead of a single large program for analyzing text, Unix had separate tools for sorting, finding unique lines, searching, counting words, and substituting characters, and users assembled them for each task. This only worked if the tools agreed on a common format, and the format they agreed on was plain text, lines of characters separated by newlines. The guidance that came to be called the Unix philosophy is usually summarized in those terms: write programs that do one thing well, write programs that work together, and use text streams as the universal interface.

## Rewritten in C

The early versions of Unix were written in assembly language, which tied them to particular hardware. Thompson had created a small language called B, derived from an earlier language, BCPL, and Ritchie extended B into a new language with data types and other features suited to systems programming. He called it C.

In 1973 the Unix kernel was rewritten in C. This was unusual. Operating systems were expected to be written in assembly language for speed and control. Writing one in a higher-level language made the system far easier to modify and understand, and, more importantly, it meant that moving Unix to a different computer was mostly a matter of writing a C compiler for that machine and adjusting the small machine-dependent parts of the kernel. Unix became portable, which almost no operating system of its time was. Later in the decade it was ported to an Interdata machine and then to many others.

Thompson and Ritchie presented Unix publicly in a paper in 1974, and interest outside Bell Labs surged.

## The Consent Decree and the Universities

The reason Unix spread the way it did was legal. Under a 1956 consent decree settling an antitrust case, AT&T, Bell Labs' parent, was barred from entering businesses outside the regulated telephone business, including selling computers or software. It could not sell Unix as a product. What it could do was license it, for modest fees, to universities and research institutions, and it did, with source code included.

Universities had PDP-11s, students, and an appetite for a system they could study and change. Unix became the operating system that a generation of computer science students learned on. At the University of New South Wales, John Lions wrote a line-by-line commentary on the Unix kernel source for his students; when AT&T later tightened its licensing terms, the commentary circulated for years as a much-copied underground document.

The most important of the university versions came from the University of California, Berkeley. Graduate students there, notably Bill Joy, added improvements and new programs, including the vi text editor and the C shell, and began distributing their additions as the Berkeley Software Distribution, or BSD. With funding from DARPA, which wanted a common platform for its research networks, Berkeley added an implementation of the TCP/IP network protocols to BSD in the early 1980s. That made Unix machines the natural hosts of the growing internet, and the Berkeley networking code was widely adopted, eventually by other operating systems.

## The Unix Wars and After

In 1984 the breakup of AT&T released it from the consent decree, and it began to market Unix commercially, promoting its System V version. Meanwhile workstation companies such as Sun built their own Unix variants, often based on BSD, and computer makers from IBM to Hewlett-Packard to DEC sold their own. The result was a proliferation of almost-compatible systems, each with its own extensions, and a long period of commercial infighting over standards that came to be called the Unix wars. Standards such as POSIX, which defined a common programming interface, tried to restore order, with partial success.

Two developments outside the commercial fight determined where Unix ideas would end up. In 1983 Richard Stallman announced the GNU project, to create a complete Unix-like system made entirely of free software, which anyone could use, study, modify, and share. Over the following years GNU produced a compiler, an editor, a shell, and most of the standard tools, but its kernel lagged. In 1991 a Finnish student, Linus Torvalds, released a kernel he had written as a hobby, called Linux. Combined with GNU's tools, it formed a complete, free, Unix-like operating system. Around the same time, a lawsuit by AT&T's Unix business against the Berkeley distribution cast a legal shadow over BSD for several years, which may have helped Linux gather momentum. The free BSD descendants survived and continue today.

Ritchie and Thompson received the Turing Award in 1983 for their work on Unix. By then they had already moved on, and Bell Labs researchers went on to design another system, Plan 9, that pushed the everything-is-a-file idea further.

## Everywhere, Mostly Invisible

Unix's descendants are now nearly everywhere computers are. Linux runs most of the world's servers, most supercomputers, and the infrastructure of the large cloud providers. Android phones run on a Linux kernel. Apple's macOS descends through the NeXTSTEP operating system from the Mach kernel and BSD, and it has been certified as conforming to the formal Unix standard; iOS shares its foundations. Network routers, televisions, cars, and countless embedded devices run Linux or a BSD variant.

The more durable legacy may be the ideas. Hierarchical file systems, the shell as a programmable command language, pipes, plain text as a common format, small composable tools, and a portable system written in a high-level language all became defaults that later designers either adopted or defined themselves against. A modern software developer typing commands in a terminal, chaining a search into a sort into a count, is working in a style laid down on a cast-off minicomputer by people who had just lost the large project they were supposed to be working on, and decided to build a smaller one instead.

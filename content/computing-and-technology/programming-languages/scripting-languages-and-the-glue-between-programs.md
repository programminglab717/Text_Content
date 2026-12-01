# Scripting Languages and the Glue Between Programs

A system administrator in the 1980s needs to find every log file older than a week, compress it, move it to an archive directory, and send a summary of the space reclaimed by email. Each step is easy on its own; the operating system already has programs that list files, compress them, move them, count bytes, and send mail. What the administrator needs is a way to tie those programs together, run them in the right order, pass the output of one to the input of the next, and handle the occasional exception. Writing a C program for this would take an afternoon and require recompiling every time the requirements changed. Writing a short script takes ten minutes and can be edited on the spot.

That kind of work, coordinating other programs, transforming text, and automating repetitive tasks, gave rise to a whole family of programming languages. They came to be called scripting languages, after the idea of a script that directs actors who already know how to perform. Over time, the family grew far beyond its origins, and some of its members now run large portions of the web, scientific computing, and data analysis.

## The Shell as a Language

The first widely used scripting language was the command shell itself. On Unix, the shell is the program that reads commands typed by a user and runs them, and from early on it could also read commands from a file. The Unix philosophy encouraged small programs that each did one thing well and communicated through plain text, and the shell's pipe operator, which connects the output of one program to the input of another, made combining them effortless. A single line could list files, filter them by pattern, sort the results, and count the unique entries, all by chaining existing tools.

Stephen Bourne's shell, released with a version of Unix in the late 1970s, added proper programming constructs: variables, conditionals, loops, and functions. Shell scripts became the standard way to configure and automate Unix systems, and they still are. The startup sequences of many operating systems, the build scripts of countless software projects, and the deployment pipelines of modern cloud services are full of shell code.

The shell's limitations are well known. Everything is a string, so arithmetic and data structures are awkward. Quoting rules are subtle, and the treatment of spaces in file names has caused untold numbers of bugs. Error handling is weak by default. The shell is excellent at its core task of running programs and connecting them, and progressively worse as scripts grow into anything resembling an application.

## Awk and the Text-Processing Tradition

In 1977, Alfred Aho, Peter Weinberger, and Brian Kernighan at Bell Labs created awk, named after their initials. Awk was built for a specific and very common task: reading a text file line by line, splitting each line into fields, and doing something with lines that match certain patterns. An awk program is a list of patterns and actions. For each line of input, awk checks each pattern and runs the corresponding action when it matches. Fields are automatically split on whitespace and available by number, so summing the third column of a file takes a single short line.

Awk introduced many people to ideas that later scripting languages made central: associative arrays that map strings to values, automatic conversion between strings and numbers, and built-in regular expressions. It showed that a language specialized for text processing could make an enormous class of everyday tasks almost trivial.

## Perl: The Swiss Army Chainsaw

Larry Wall released Perl in 1987, initially to make report processing easier on the systems he managed. Perl absorbed features from the shell, from awk, from the stream editor sed, and from C, and combined them into a single language that could do everything those tools did and more. Regular expressions were built into the syntax. Strings, lists, and hash tables were all first-class. Perl could call system programs, manipulate files, talk to networks, and process text with remarkable conciseness.

Wall, who had studied linguistics, designed Perl to be expressive in the way natural languages are, with many ways to say the same thing and conventions that let experienced users write very compact code. The Perl community adopted the slogan that there is more than one way to do it. In the 1990s, when the web arrived, Perl became the dominant language for writing the small programs that generated dynamic web pages through the common gateway interface, and for a while it was the duct tape holding much of the early web together. Its large archive of reusable modules, known as CPAN, was an early model of the package repositories that every language now has.

Perl's flexibility had a price. Code written by one programmer in one style could be nearly unreadable to another, and Perl gained a reputation as a write-only language. A long-delayed redesign, which eventually became a separate language called Raku, divided the community's energy. As the 2000s went on, many of Perl's users moved to newer alternatives.

## Tcl and Ousterhout's Argument

John Ousterhout, a professor at Berkeley, created Tcl in the late 1980s as an embeddable command language: a small interpreter that application developers could build into their programs, so that users could configure and extend them by writing scripts. Its companion toolkit, Tk, made it easy to build graphical interfaces and was later borrowed by other languages, including Python.

In the late 1990s Ousterhout wrote an influential essay arguing that scripting languages and system programming languages served fundamentally different roles. System languages like C and C++ were for building components: efficient, strongly typed, carefully engineered. Scripting languages were for gluing those components together: typeless or weakly typed, interpreted, and optimized for programmer speed rather than machine speed. He predicted that scripting would become an ever larger share of programming as computers got faster and the cost of programmer time came to dominate.

The prediction was largely right about the trend, though the clean division he described has blurred. Scripting languages grew features for building large systems, and system languages adopted conveniences once associated with scripting.

## Python, Ruby, and the Rise of the General-Purpose Script

Guido van Rossum began Python around 1990, drawing on his experience with ABC, a teaching language he had worked on at a research institute in the Netherlands. Python aimed for clarity. Its use of indentation to define blocks, which startled programmers used to braces, forced code into a consistent visual shape, and its community developed a strong culture around readability, in deliberate contrast to Perl's flexibility. Python's standard library was large, so that many tasks required no external packages, a property its users described with the phrase "batteries included."

Python grew slowly through the 1990s and then steadily for decades. Its ability to wrap libraries written in C and Fortran made it an attractive front end for numerical computing, and a set of libraries for arrays, data analysis, and plotting turned it into the dominant language for scientific computing and data science. It also became central to machine learning research, where its role is precisely the one Ousterhout described: high-level glue directing heavy computations performed by optimized code written in other languages.

Ruby, created by Yukihiro Matsumoto in Japan in the mid-1990s, combined Perl's text-processing power with a thoroughly object-oriented design influenced by Smalltalk. Ruby gained worldwide attention in the mid-2000s with the Rails web framework, which made building database-backed web applications dramatically faster and influenced web frameworks in nearly every other language.

## The Accidental Giants

Two scripting languages reached a scale their creators could hardly have imagined. PHP began in the mid-1990s as a set of tools Rasmus Lerdorf wrote to manage his personal home page, and it grew, with limited initial design, into a language embedded in HTML for building dynamic websites. Easy to deploy on cheap web hosting, it powered a vast portion of the web, including some of its largest sites and its most popular blogging and content management systems.

JavaScript was created by Brendan Eich at Netscape in 1995, famously in a matter of days, as a scripting language for web pages. It was intended for small tasks: validating a form, reacting to a click. Because it was the only language every web browser could run, it became the platform for entire applications, then moved to servers through Node.js, and is now among the most widely used programming languages in existence.

Lua, developed at a university in Rio de Janeiro in the early 1990s, took the embedding role that Tcl had pioneered and refined it into a small, fast, cleanly designed language. It is widely used for scripting inside video games and other applications that need user-extensible behavior.

## What "Scripting" Means Now

The label has lost much of its original meaning. Python and JavaScript run enormous, carefully engineered systems; modern JavaScript engines compile to fast machine code; gradual type systems have brought static checking to languages once defined by its absence. What remains of the old distinction is a sensibility: a preference for getting something working quickly, for interactive experimentation, for programs that can be read and changed on the spot rather than built and deployed. The administrator gluing together system tools in the 1980s and the data scientist calling optimized libraries from an interactive notebook are doing the same kind of work. Scripting languages exist because so much of programming is not building components, but connecting them.

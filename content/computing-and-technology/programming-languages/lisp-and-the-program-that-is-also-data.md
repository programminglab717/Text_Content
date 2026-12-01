# Lisp and the Program That Is Also Data

Open a Lisp program and the first thing you notice is the parentheses. They nest and stack and pile up at the ends of lines in clusters of five or six, and newcomers tend to find them either faintly comic or actively hostile. But the parentheses are not decoration, and they are not an accident of an era that lacked better ideas about syntax. They are the visible surface of the single idea that has kept Lisp alive for more than six decades: a Lisp program is written in the same data structure that Lisp programs manipulate. Code and data share one form, and almost everything distinctive about the language follows from that.

## A Notation That Escaped Its Author

Lisp was created by John McCarthy at MIT in the late 1950s. McCarthy was interested in artificial intelligence, a field he had helped name, and he wanted a language suited to symbolic reasoning, to manipulating expressions, formulas, and lists of symbols rather than arrays of numbers. Fortran, the dominant high-level language of the moment, was built for numerical work and was awkward at this.

McCarthy's central paper on the language, published in 1960, presented Lisp partly as a mathematical formalism. He showed how a small number of primitive operations on lists, together with conditional expressions and recursive function definitions, could express any computable function. As part of this demonstration he wrote a function called `eval`, which took a Lisp expression represented as a list and computed its value. It was, in effect, a Lisp interpreter written in Lisp, and McCarthy intended it as a theoretical device for describing the language.

The story goes that Steve Russell, one of McCarthy's students, read the definition of `eval` and realized that if he translated it by hand into machine code for the IBM 704, the result would be a working interpreter. McCarthy reportedly thought this confused theory with practice. Russell did it anyway, and it worked. A notation meant for papers had become a running system almost by accident.

That IBM 704 left a permanent mark on the language's vocabulary. The two basic operations for taking apart a list cell are called `car` and `cdr`, names derived from parts of the 704's machine words: the "address" and "decrement" fields of a register. Generations of programmers have used these words without knowing they refer to hardware that was scrapped long before they were born.

## Lists All the Way Down

The basic structure of Lisp is the cons cell, a pair of two slots. Chain cons cells together, with the first slot of each holding an element and the second pointing to the next cell, and you get a list. Nest lists inside lists and you can represent trees of any shape. A Lisp program is written as such a tree, in a notation called the symbolic expression, or s-expression. A function call is a list whose first element names the function and whose remaining elements are the arguments:

```lisp
(+ 1 (* 2 3))
```

There is no operator precedence to remember, because there are no infix operators. Every compound form looks the same: an opening parenthesis, an operator, some operands, a closing parenthesis. Definitions, conditionals, loops, and variable bindings all take this shape. The uniformity can be tiring to read at first, but it means the syntax of the entire language can be described in a few sentences.

It also means that a Lisp program, read into memory, is simply a nested list. The reader that parses source text produces ordinary data structures, the same lists any program could build or inspect. This property, which goes by the slightly intimidating name of homoiconicity, is what makes Lisp different in kind from languages whose source code must be parsed into a specialized internal tree that ordinary programs cannot easily touch.

## Macros: Programs That Write Programs

The most consequential use of this property is the Lisp macro. A macro is a function that runs before the program is evaluated, receives some piece of code as a list, and returns a new list to be evaluated in its place. Because code is just lists, a macro can take apart its input, rearrange it, add to it, and construct entirely new forms using the same operations a programmer uses on any other data.

The practical effect is that Lisp programmers can add new syntax to the language without modifying the compiler. If a programmer wants a looping construct that the language lacks, or a notation for describing state machines, or a way to define database queries that reads naturally, they can write a macro that translates the new form into existing ones. Much of what looks like built-in syntax in a mature Lisp is itself implemented as macros on top of a small core.

Text-based macro systems, like the preprocessor in C, operate on character strings and are notoriously fragile. Lisp macros operate on structure, which makes them far more reliable, though not free of hazards. A careless macro can accidentally capture a variable name from the code around where it is used, producing bugs that are confusing to trace. The Scheme branch of the Lisp family developed "hygienic" macro systems that track where names come from and prevent such accidental capture, at the cost of some complexity in how macros are written.

## Inventions Along the Way

Lisp introduced or popularized an unusual number of ideas that later became ordinary. Automatic memory management is the most important. Lisp programs create list cells constantly and abandon them just as fast, and requiring programmers to free each one by hand would have been impractical. McCarthy's group devised a garbage collector that periodically found cells no longer reachable from the running program and reclaimed them. Garbage collection is now standard in most widely used languages, and it began here.

The conditional expression, an `if` that returns a value rather than merely choosing which statement to execute next, also appeared early in Lisp, as did the use of recursion as a primary means of control rather than an exotic capability. Functions in Lisp were values that could be passed to other functions and returned from them, an idea now found in nearly every mainstream language. The interactive read-eval-print loop, in which a programmer types an expression and immediately sees its result, is a Lisp tradition that spread to Python, JavaScript consoles, and countless other environments.

Dynamic typing, where values rather than variables carry types and errors are detected when an operation is attempted, was natural to Lisp's symbolic style. So was the idea of a running program that a programmer could modify while it ran, redefining functions without stopping the system.

## A Family, Not a Language

By the 1970s, Lisp had fractured into many dialects, each associated with a different institution or machine. Two lines proved especially important. Scheme, designed in the mid-1970s by Guy Steele and Gerald Jay Sussman at MIT, stripped the language down to a minimal and mathematically clean core. It adopted lexical scoping, in which a variable refers to the binding visible where the code is written rather than wherever the program happens to be when it runs, and it treated functions with complete consistency. Scheme became a favorite teaching language, most famously in an introductory MIT course whose textbook influenced generations of computer scientists.

Common Lisp went the other way. Produced in the 1980s as an effort to unify the various large dialects in use for AI research, it was big, practical, and full-featured, with a sophisticated object system, a condition system for handling errors that allowed recovery without unwinding the stack, and an extensive standard library. It was standardized formally in the following decade.

For a while there were even Lisp machines: computers built by companies such as Symbolics and LMI whose hardware and operating systems were designed specifically to run Lisp, with entire environments, editors, and network software written in the language. They were remarkable development platforms. They were also expensive, and when the general-purpose workstations of the late 1980s became fast enough to run Lisp well, and when funding for artificial intelligence research contracted, the specialized machines lost their market.

## Why It Keeps Coming Back

Lisp has never been a dominant language in industry, yet it has never disappeared. The Emacs text editor is built around its own Lisp dialect, and users extend it in that language. AutoCAD shipped with a Lisp for scripting. In the late 2000s, Clojure brought a modern Lisp to the Java Virtual Machine, combining the classic syntax with immutable data structures and a strong emphasis on concurrency, and it found a dedicated following among working programmers. Racket, which descends from Scheme, has become a platform for building new languages, which is a natural use for a system whose central strength is treating code as material.

The deeper influence is harder to measure. Many features that programmers in other languages now take for granted traveled from Lisp: closures, garbage collection, interactive consoles, first-class functions. A joke long told among programmers holds that any sufficiently complicated program in another language eventually contains an informal, buggy reimplementation of half of Lisp. Like most programmer jokes it exaggerates. But it points at something true. When a system needs to be extended, configured, or scripted by its users, someone ends up designing a small language, and the simplest small language to design, parse, and evaluate is one in which every expression is a parenthesized list. McCarthy found that shape early, and the field keeps rediscovering it.

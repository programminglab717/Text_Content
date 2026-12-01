# Regular Expressions, From Neurons to Grep

A string of characters like `^\d{3}-\d{4}$` looks, to the uninitiated, like something a cat produced by walking across a keyboard. To a programmer it is a precise and compact description: the beginning of a line, then exactly three digits, then a hyphen, then exactly four digits, then the end of the line. That small, dense notation is a regular expression, and it is one of the few pieces of theoretical computer science that nearly every working programmer uses every week, usually without thinking about where it came from.

Its origins lie in an unlikely place, and its later history is a story of a clean mathematical idea being extended, sometimes unwisely, until it became something much more powerful and much more dangerous than its inventors intended.

## A Model of the Nervous System

In the 1940s, Warren McCulloch and Walter Pitts proposed a simplified mathematical model of neurons as on-off units that fire depending on their inputs. In the 1950s, the mathematician Stephen Kleene studied what kinds of patterns of input such networks could recognize. He found that the answer could be described with a small algebra. Patterns could be built from single symbols using three operations: concatenation, meaning one pattern followed by another; alternation, meaning either one pattern or another; and repetition, meaning a pattern occurring zero or more times. Kleene called the sets of sequences describable in this way "regular events," and the repetition operator still bears his name as the Kleene star.

Kleene's work connected to another line of research on finite automata, abstract machines with a fixed number of states that read input one symbol at a time and move from state to state according to fixed rules. A finite automaton accepts an input if, after reading it, the machine ends in one of its designated accepting states. The central result, now taught in every theory of computation course, is that regular expressions and finite automata describe exactly the same family of languages. Any regular expression can be converted into an automaton that recognizes the same strings, and any automaton can be described by a regular expression.

This equivalence has practical consequences. A finite automaton needs only a fixed amount of memory regardless of input length, and it processes each input character in a fixed amount of time. Matching a regular expression, if done by building an automaton, takes time proportional to the length of the text. There is also a limit to what regular expressions can do: because a finite automaton can only remember which of its finitely many states it is in, it cannot count without bound. No true regular expression can check that parentheses are properly balanced to arbitrary depth, for example.

## Ken Thompson Brings It to the Screen

For about a decade, regular expressions remained a topic for theoreticians. Then Ken Thompson, later a co-creator of Unix, put them to work. In the late 1960s he published a short paper describing a method for searching text for a regular expression by compiling the expression into machine code for an IBM computer. His technique built what is called a nondeterministic automaton, one that can be in several states at once, and simulated it by tracking the whole set of current states as each character arrived. This guaranteed matching in time proportional to the text length multiplied by the size of the expression, with no possibility of blowing up.

Thompson built regular expression search into the QED text editor and later into ed, the standard editor of early Unix. In ed, the command to print every line matching a pattern was written as `g/re/p`: globally, for the regular expression, print. When that operation was extracted into a standalone program for searching files, it was named after the command, and grep became one of the most used tools in computing. Other Unix tools followed: the stream editor sed for transforming text, and awk for processing structured text files, both built around regular expressions.

The notation grew practical conveniences along the way. A dot matched any character. Square brackets defined character classes, such as any digit or any lowercase letter. Anchors matched the beginning or end of a line. A plus sign meant one or more repetitions, and a question mark meant an optional element. These extensions were all expressible in terms of Kleene's original three operations; they were shorthand, not new power.

## Perl and the Great Expansion

The next major shift came with Perl in the late 1980s and especially in the 1990s. Larry Wall designed Perl as a language for text processing, and he made regular expressions central to it, integrated into the syntax rather than relegated to a library. Perl's regular expressions gained a host of new features: non-greedy quantifiers that match as little as possible, lookahead and lookbehind assertions that check what surrounds a position without consuming it, named groups, and backreferences.

Backreferences in particular changed the nature of the tool. A backreference lets a pattern refer to text matched earlier in the same pattern, such as requiring that a word be repeated twice in a row. This is useful, and it is fundamentally beyond the power of a finite automaton, because matching it requires remembering arbitrary amounts of text. With backreferences, what programmers call regular expressions are no longer regular in Kleene's mathematical sense. Matching them in full generality is a computationally hard problem.

Perl's version of regular expressions became the de facto standard. A library written in the late 1990s to bring Perl-compatible regular expressions to C programs, known as PCRE, was adopted widely, and Python, Java, JavaScript, Ruby, PHP, and .NET all implemented regex engines whose syntax and behavior closely followed Perl's.

## The Backtracking Trap

To support features like backreferences, most of these engines abandoned Thompson's automaton simulation in favor of a different strategy: backtracking. A backtracking matcher tries one way to match the pattern, and if it fails at some point, it goes back to the most recent choice and tries the next alternative. This is intuitive and handles every feature, but it has a catastrophic worst case. For certain patterns and inputs, the number of combinations the matcher explores grows exponentially with the length of the input.

The classic example involves nested repetition, such as a group containing a repeated element that is itself repeated, applied to a string that almost matches but fails at the very end. The matcher tries every possible way of dividing the characters among the inner and outer repetitions before concluding that no division works. For a string of a few dozen characters, this can take longer than anyone is willing to wait. An automaton-based matcher would reject the same input in microseconds.

This problem, sometimes called catastrophic backtracking, is not merely theoretical. It has been used as a denial-of-service attack, where an attacker sends carefully constructed input to a web application whose validation uses a vulnerable pattern, tying up a server's processor. In 2019, a major internet infrastructure company suffered a widespread outage after deploying a firewall rule containing a regular expression that backtracked badly, driving processor usage to its maximum across its network. Episodes like this have led to the recognition of regular expression denial of service as a named class of vulnerability.

## Returning to the Automaton

The answer, for many purposes, has been to go back to Thompson. In the late 2000s, Russ Cox published a series of widely read articles explaining automaton-based matching and showing how dramatically backtracking engines could be outperformed on pathological cases. He also developed RE2, a regular expression library that guarantees matching time linear in the size of the input by deliberately omitting features, such as backreferences, that cannot be implemented with automata. Go's standard library uses the same approach, and Rust's widely used regex crate likewise guarantees linear time. Tools like ripgrep, a fast modern search utility, build on such engines.

The trade-off is clear. Perl-style engines offer more expressive power and familiar behavior, at the risk of unpredictable performance. Automaton-based engines offer a guarantee, at the cost of a few advanced features. For code that processes untrusted input, the guarantee is often worth more.

## Living With the Notation

Regular expressions are frequently mocked as unreadable, and the mockery is fair. A complex pattern packs a great deal of logic into a short space with no names or comments, and it can be nearly impossible to verify by inspection. Several languages support a verbose mode in which whitespace is ignored and comments are allowed inside patterns, which helps. Experienced programmers also learn when not to reach for a regular expression: parsing nested structures like HTML or programming language syntax calls for a real parser, since the underlying theory says regular expressions cannot handle arbitrary nesting.

Within their proper domain, though, few tools are as effective. Finding every date in a log file, validating the rough shape of an identifier, or splitting a line on irregular whitespace can each be expressed in a handful of characters. The notation Kleene devised to describe the behavior of idealized neurons ended up as a feature of nearly every text editor, programming language, and command line in existence, and Thompson's method for running it efficiently, after a long detour, is once again regarded as the right way to do it.

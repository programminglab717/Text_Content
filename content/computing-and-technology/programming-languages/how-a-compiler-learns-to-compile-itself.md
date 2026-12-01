# How a Compiler Learns to Compile Itself

The compiler for the Go programming language is written in Go. The compiler for Rust is written in Rust. The most widely used C compilers are written in C or its close relative C++. This arrangement is so common that programmers rarely stop to think about how strange it is. To build a Go compiler from its source code, you need a working Go compiler. To get that working compiler, you would need to have built it from source, which requires a Go compiler. Somewhere, the circle must have a beginning, and the process of finding that beginning is called bootstrapping, after the old image of a person lifting themselves off the ground by pulling on their own boots.

The puzzle is not merely a curiosity. It touches on how languages are born, why language designers want their compilers written in the language they compile, and a surprisingly deep question about whether anyone can truly trust the software they run.

## Why Bother With Self-Hosting

A compiler that is written in the language it compiles is called self-hosting. There is no technical requirement that compilers be self-hosting; a compiler for any language can be written in any other language with enough capability. Yet language communities pursue self-hosting with real determination, for several reasons.

The first is a form of testing. A compiler is a large, intricate program that exercises a great deal of a language: data structures, string handling, recursion, error reporting, performance-sensitive loops. If a language can comfortably express its own compiler, that is good evidence that it is suitable for serious work. Compiling the compiler with itself is also a demanding test of correctness, since a subtle miscompilation tends to produce a broken compiler that fails quickly and visibly.

The second reason is social. The people most motivated to improve a compiler are the language's own enthusiasts, and they would usually rather work in the language they care about. A Rust compiler written in some other language would require every contributor to be fluent in that language too. Self-hosting means that the language's users can become its maintainers without learning anything else.

The third reason is that improvements compound. When the compiler gets better at optimizing code, the compiler itself, being code in that language, gets faster at compiling. When the language gains a useful feature, the compiler's own developers can use it.

## The First Rung of the Ladder

Every self-hosting compiler began as a compiler written in something else. The usual path runs in stages. First, a developer writes a compiler, or sometimes just an interpreter, for the new language using an existing language. This first implementation may be crude, slow, and support only part of the new language, but it only needs to be good enough to compile one specific program: a second compiler for the new language, written in the new language itself.

Once that second compiler can be built using the first one, the original is no longer strictly needed. The new compiler can compile its own source code, producing a fresh copy of itself. From that point on, each new version of the compiler is built using the previous version. The language has lifted itself off the ground.

Rust followed this path. Its earliest compiler was written in OCaml, a language well suited to writing compilers, and once the language had matured enough, the developers wrote a new compiler in Rust and used the OCaml version to build it for the first time. Go took a different route. Its original compiler was written in C, and years later, rather than rewrite it by hand, the team used an automated tool to translate the C source code into Go, cleaned up the result, and released a version of Go whose compiler was written entirely in Go. After that release, building Go from source required a previous Go release instead of a C compiler.

The same pattern appears much further back. Early compilers were often bootstrapped from assembly language, with a minimal compiler written by hand in assembly and then used to build a more capable compiler in the high-level language. Niklaus Wirth's Pascal implementations made the problem of porting easier by compiling to an intermediate code for an imaginary simple machine. Moving Pascal to a new computer required only writing a small interpreter for that imaginary machine, after which the compiler, itself distributed in intermediate code, could run and compile programs immediately. That design helped Pascal spread to many computers in the 1970s, and the idea of a portable intermediate form became central to later systems.

## The Problem of the Lost Ancestor

Bootstrapping has a strange consequence. Once a compiler is self-hosting, its source code alone is no longer enough to produce it. You also need a binary of some earlier version. Over time, the chain of ancestors can become long and partly lost. A modern compiler was built by its predecessor, which was built by its predecessor, back through years or decades of releases, and the original seed may have been written in another language for a machine that no longer exists.

This creates practical difficulties. Someone porting a self-hosted compiler to a brand-new processor architecture cannot simply compile it there, because there is no compiler there to do the compiling. The standard solution is cross-compilation: run an existing compiler on a machine where it already works, but configure it to generate code for the new architecture. The output is a compiler binary that runs on the new machine, and from then on, the new platform can build its own compilers.

It also creates a curious kind of hidden knowledge. A compiler's source code might, for instance, contain a line that turns the escape sequence for a newline into the character it represents by writing, in effect, "a newline is a newline." That code works only because the compiler that builds it already knows what a newline is. The information is not in the source; it is carried forward in the binary, generation after generation. Ordinarily this is harmless. But it suggests that some of a compiler's behavior can live entirely in its executable ancestry, invisible to anyone reading the source.

## Reflections on Trust

Ken Thompson, one of the creators of Unix, turned this observation into one of the most unsettling short essays in computing. In his lecture accepting the Turing Award in 1984, he described how a compiler could be modified to recognize when it was compiling the system's login program and insert a hidden backdoor that would accept a secret password. That much would be detectable by reading the compiler's source. So he went further: the compiler could also be modified to recognize when it was compiling a compiler, and in that case insert both the login backdoor and the code for inserting itself. Once a compromised compiler binary had been built, the malicious lines could be removed from the compiler's source entirely. Every future compiler built with the compromised binary would carry the trap forward, even though no human-readable source code anywhere showed it.

Thompson's point was not really about compilers. It was that no amount of source code inspection can establish trust in a system if you did not also build every tool in the chain yourself, and you cannot build those tools without other tools. Trust in software ultimately bottoms out in trust in people and processes. The essay has been required reading in computer security ever since.

## Building Trust Back Up

For years, Thompson's attack was regarded as essentially unanswerable in practice. Later work has found partial answers. One technique, developed and analyzed in detail by David A. Wheeler, is called diverse double-compiling. The idea is to compile the suspect compiler's source code using a completely different, independently developed compiler, then use the result to compile the suspect compiler's source again. If the final output is bit-for-bit identical to the original suspect binary, then the binary faithfully corresponds to its source, unless both independent compilers were compromised in the same coordinated way, which is far less likely.

This depends on compilation being deterministic, so that the same input always produces exactly the same output. Historically that was often not true: compilers embedded timestamps, file paths, or randomly ordered data in their outputs. The reproducible builds movement, which spread through several Linux distributions and open-source projects, has worked to eliminate these sources of variation so that anyone can rebuild a published binary from source and confirm that it matches.

A more radical project tries to shrink the trusted seed itself. Groups working on bootstrappable builds have constructed chains that start from a tiny binary, small enough to be audited by hand in its raw machine code form, which builds a slightly larger tool, which builds a simple assembler, which builds a minimal compiler for a subset of C, and so on, rung by rung, until a full modern compiler toolchain emerges without depending on any pre-existing large compiler binary. The goal is to make the whole ancestry of a system inspectable, so that the hidden inheritance Thompson described has nowhere to hide.

It is a slightly dizzying thought that the tools on which nearly all software depends rest, in the end, on a long chain of programs that built one another, and that the very first link was some human writing machine instructions by hand. Most of the time nobody needs to think about that chain. Bootstrapping is the discipline of remembering that it exists, and occasionally of rebuilding it from the bottom to be sure it still holds.

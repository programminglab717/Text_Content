# System/360 and the Invention of Compatibility

Somewhere in a bank's data center today, a program written decades ago is processing transactions. The people who wrote it have retired. The hardware it first ran on was scrapped long ago and replaced, several times, by machines thousands of times faster. Nobody has recompiled the program, and nobody needs to. It runs because of a decision IBM made in the early 1960s, one that its own executives regarded as enormously risky: that every computer the company sold, from the smallest to the largest, would run the same software.

That decision, embodied in the family of machines called System/360, did more than secure IBM's dominance for a generation. It turned the computer from a piece of custom equipment into a platform, and it introduced the idea that software might outlive the machine it was written for.

## A Company Competing With Itself

By the early 1960s IBM was the largest computer maker in the world, and its product line was a mess. It sold several families of incompatible machines aimed at different customers. The 1401 was a popular, relatively affordable business computer. The 7090 and its relatives served scientific and engineering work. Other lines handled other niches. Each had its own instruction set, its own peripherals, its own programming tools, and its own operating software.

This was costly for everyone. IBM had to maintain multiple engineering teams, write and support multiple sets of software, and manufacture incompatible peripherals. Customers had it worse. A company that outgrew its 1401 and wanted something more powerful had to rewrite all its programs for a different machine. Every upgrade was effectively a migration, expensive and disruptive, which gave the customer a natural moment to consider buying from a competitor instead.

IBM's leadership, under Thomas Watson Jr., concluded that the situation could not continue. A planning group recommended a radical response: replace nearly the entire product line with a single, compatible family of new computers spanning a wide range of price and performance. A small machine and a large one would differ in speed, memory, and cost, but a program written for one would run on the other. Customers could grow without rewriting.

## Architecture as a Separate Thing

The key intellectual move behind System/360 was the separation of a computer's architecture from its implementation. Gene Amdahl, Gerrit Blaauw, and Fred Brooks led the design of the architecture, and they defined the term in essentially the sense it still carries: the structure of the machine as seen by a programmer, its instructions, registers, data formats, addressing, and behavior, independent of how any particular model achieved it in hardware.

That definition sounds obvious now. At the time, it was not. Each earlier computer had been designed as a single object, its instruction set shaped by whatever circuits were convenient. System/360 specified the architecture first, in a document that every engineering team had to honor, and then let different groups build different machines to that specification.

Several of the architectural choices became permanent features of the industry. The 360 used an eight-bit byte as its basic unit of storage, each byte individually addressable, at a time when six-bit characters were common. It used thirty-two-bit words, sixteen general-purpose registers, and a single instruction set that handled both the decimal arithmetic business customers needed and the floating-point arithmetic scientists needed. Character data used IBM's own EBCDIC encoding rather than the newly emerging ASCII standard, which caused incompatibilities that lasted for decades.

The way the smaller models met the full specification was just as important. A full instruction set implemented directly in circuitry would have been too expensive for the low end. Instead, the smaller models used microprogramming, an idea Maurice Wilkes had proposed at Cambridge in the early 1950s. Each machine instruction was executed by a sequence of simpler internal steps stored in a fast control memory. A cheap model could execute a complex instruction slowly through many microsteps; an expensive model could do it quickly in dedicated hardware. Both produced the same result. Microcode also allowed some models to emulate older IBM machines, so customers could run their existing 1401 programs while they gradually moved to native 360 software. That bridge was a large part of what persuaded customers to switch.

## The Bet

IBM announced System/360 in April 1964, unveiling multiple models and a large range of peripherals at once. The cost of developing the family, including new factories, a new form of hybrid circuit packaging the company called Solid Logic Technology, and an enormous software effort, was estimated in the press of the time at several billion dollars, more than the company's annual revenue. Fortune magazine described it as a gamble. It was widely said inside and outside the company that if the 360 failed, IBM might fail with it.

The hardware largely worked. The software nearly did not. OS/360, the operating system meant to run across the family, was one of the largest programming projects anyone had attempted, and it fell badly behind schedule. IBM added programmers, and the project fell further behind. Fred Brooks, who managed it for a period, later wrote The Mythical Man-Month, a book of essays drawn from the experience. Its most famous observation, often called Brooks's law, is that adding people to a late software project makes it later, because new people must be trained and because the communication overhead among team members grows faster than the team does. The book became one of the founding texts of software engineering, an unusual case of a failure generating a discipline.

IBM eventually shipped interim operating systems for smaller configurations and delivered OS/360 in stages. Customers grumbled and bought anyway. Orders far exceeded expectations, and the 360 became one of the most successful products in the history of business.

## What Compatibility Did to the Market

System/360 transformed the economics of computing in ways IBM only partly intended.

The first effect was lock-in. Once a customer had built its operations on 360 software, moving to another vendor meant the very rewrite that compatibility was supposed to eliminate. IBM's competitors, a group the press nicknamed Snow White and the Seven Dwarfs, including Burroughs, Sperry Rand, Honeywell, Control Data, NCR, RCA, and General Electric, found themselves fighting for the customers IBM did not already hold. Within a decade RCA and General Electric had left the mainframe business.

The second effect was that the architecture became a standard other companies could build to. If the 360 specification defined what a program could expect, then anyone who built a machine to that specification could run the same programs. Gene Amdahl left IBM and founded his own company to build plug-compatible mainframes that ran IBM software, sold at lower prices. Other firms made plug-compatible disks, tapes, and memory. IBM had created an ecosystem it did not entirely control.

The third effect was the birth of an independent software industry. In 1969, facing an antitrust suit from the United States government, IBM announced that it would begin pricing much of its software and services separately from its hardware, a move known as unbundling. Before that, software came free with the machine, which made it hard for anyone else to sell programs. Afterward, a market for commercial software products could develop. The antitrust case itself dragged on for thirteen years before the government dropped it in 1982, by which time the industry had shifted under everyone's feet.

## Batch Jobs and Transactions

The 360 era established the patterns of corporate computing for a generation. Work was organized into batch jobs submitted with a notoriously cryptic job control language, run overnight, producing reports and updating master files on tape and disk. Gradually, online transaction processing grew alongside batch work: terminals in branch offices and airline counters sending short requests to a central machine that updated a shared database and replied within seconds. Airline reservations, bank teller systems, and inventory control all took this form. The mainframe became the system of record, the authoritative copy of a company's money and obligations.

The architecture also evolved without breaking. System/370 in the early 1970s added virtual memory across the line. Later generations extended addressing to thirty-one bits and then to sixty-four, added new instructions, and moved through every change in semiconductor technology. IBM's current mainframes are the direct descendants of the 360, and they still execute programs written for it.

## Why It Lasted

It is tempting to treat the mainframe as a relic that the personal computer and the network defeated. In terms of attention and growth, that is roughly what happened. Minicomputers, then workstations, then PCs and servers built from commodity parts took over most of the computing world, and the mainframe went from being synonymous with computing to being a specialty.

But it never disappeared, and the reasons are worth taking seriously. Large organizations have accumulated vast amounts of working code on mainframes, code that encodes decades of business rules and has been tested against reality in ways no rewrite could replicate quickly. The machines are built for very high reliability, for heavy input and output, and for running huge volumes of small transactions with careful accounting. And the compatibility promise has been kept for a long time, which means the cost of staying is predictable while the cost of leaving is not.

The deepest legacy of System/360 is not the mainframe at all. It is the idea that a computer is defined by an interface rather than by its circuits, and that software written to that interface is an asset with a life of its own. The x86 processor family, which has preserved compatibility with programs written for the original IBM PC across more than four decades, follows the same logic. So do operating system interfaces, virtual machines, and the instruction sets that phone chips implement. Every time a program runs on hardware its author never imagined, it is collecting on a bet IBM made in 1964.

# The Calculator Chip That Became the Microprocessor

In 1969, a Japanese calculator company called Busicom approached Intel, then a young firm known mainly for memory chips, with a request. Busicom wanted a set of custom integrated circuits for a new line of printing desktop calculators. Its engineers had sketched out a design requiring around a dozen specialized chips, each hardwired for part of the calculator's job. Intel was small and had limited design staff, and the job looked like it would stretch them badly.

What came out of that contract was not a dozen calculator chips. It was a set of four, one of which was a general-purpose processor that could be programmed to do the calculator's work and, in principle, almost anything else. Intel called it the 4004, and it is usually counted as the first commercially available single-chip microprocessor. The story of how a calculator order turned into the foundation of personal computing involves a handful of people, some fortunate contract terms, and a good deal of improvisation.

## A Simpler Architecture

The engineer assigned to work with Busicom was Ted Hoff, who had joined Intel to work on applications for its products. Looking at Busicom's design, Hoff thought it was too complicated. Many specialized chips meant many separate designs, each difficult and expensive to get right. He proposed instead a simpler arrangement inspired by general-purpose computers: a single central processing chip that would execute instructions stored in a read-only memory chip, with a separate chip for data storage and another for input and output. Instead of building the calculator's behavior into the wiring of many chips, the behavior would live in a program. Changing the product would mean changing the program, not redesigning the silicon.

Hoff worked out the architecture with Stan Mazor, another Intel engineer, and Busicom's engineers, including Masatoshi Shima, eventually agreed to the approach. But an architecture is not a chip. For months little progress was made on the actual circuit design, partly because Intel had no one available with the right expertise.

## Faggin's Silicon

That changed in 1970 when Intel hired Federico Faggin, an Italian physicist and engineer who had worked at Fairchild Semiconductor. At Fairchild, Faggin had led the development of silicon-gate MOS technology, a manufacturing process in which transistor gates were made from polycrystalline silicon rather than aluminum. Silicon gates allowed transistors to be smaller, faster, and more densely packed, and Intel had built its business on the technique. Faggin was the right person to turn Hoff's architecture into a working chip.

He arrived to find the project well behind schedule, with Shima expected from Japan to check on progress that barely existed. Faggin worked intensely to design the four chips of what Intel named the MCS-4 family: the 4001 read-only memory, the 4002 random-access memory, the 4003 shift register for input and output, and the 4004 processor itself. He developed design methods along the way, including techniques for making the silicon-gate process work in ways it had not been used before, and he worked with Shima, who stayed on to help with the logic design. Faggin later put his initials on the 4004's die, a small signature visible only under magnification.

The 4004 contained around 2,300 transistors. It was a four-bit processor, meaning it operated on numbers four binary digits at a time, which is enough to represent a single decimal digit and suited a calculator well. It ran at a clock speed below one megahertz. By any modern measure it was extraordinarily modest. But it was a complete central processor on a single chip, and that was new.

## The Rights That Mattered

Under the original contract, Busicom held rights to the design. As the project neared completion, the calculator market was growing more competitive, and Busicom wanted a lower price. Intel agreed to reduce it, and in exchange negotiated the right to sell the chips to other customers for purposes other than calculators. That trade, which seemed minor to some at the time, is the reason the 4004 became a product rather than a captive component inside one company's calculators. Intel announced the chip publicly in late 1971 with advertising that promised a new era of integrated electronics.

Not everyone at Intel was sure the product had a future. The company's business was memory, and memory was selling well. A processor needed support, documentation, development tools, and customers who understood how to use it, which was a different kind of business. Yet the idea that a single programmable chip could replace a board full of custom logic was compelling, and Intel kept going.

## Others Had Similar Ideas

The 4004 was not conceived in isolation, and its claim to being first is generally qualified. Around the same period, Texas Instruments developed single-chip calculator processors and filed patents on single-chip computers; its TMS1000 line of microcontrollers, which combined processor, memory, and input-output on one chip, became widely used in calculators, toys, and appliances. A design built by Garrett AiResearch for the central air data computer of the F-14 fighter used a set of chips that some later argued deserved recognition as an early microprocessor, though it was classified for years and never sold commercially. Other companies were working on similar ideas at the same time. The microprocessor was an invention whose time had come, made possible by integrated circuit densities that had finally reached the point where a whole processor could fit.

What distinguished the 4004 was that it was offered as a general-purpose, programmable product on the open market, with a family of supporting chips, at the start of a line of successors that would continue for decades.

## Eight Bits and a Flood of Competitors

Intel followed quickly with the 8008, an eight-bit processor that had its origin in a separate project for a terminal maker, Computer Terminal Corporation, which eventually used its own design instead. The 8008 was limited and somewhat awkward, but it handled eight-bit bytes, which made it far more suitable for text and general computing than a four-bit calculator chip.

The real breakthrough was the 8080, released in 1974 and designed with Faggin and Shima again involved. It was faster, easier to interface with other components, and much more capable. When a small New Mexico company called MITS built a kit computer around it, the Altair 8800, and it appeared on the cover of Popular Electronics at the start of 1975, hobbyists responded with an enthusiasm that surprised everyone. The Altair is often treated as the spark of the personal computer industry. Two young programmers, Bill Gates and Paul Allen, wrote a BASIC interpreter for it, the first product of the company that became Microsoft.

Faggin left Intel in 1974 and co-founded Zilog, where he and Shima developed the Z80, a processor compatible with the 8080's software but improved in many respects. The Z80 became one of the most widely used processors of its era, powering many small business computers, home computers, and later countless embedded devices.

Meanwhile, a group of engineers who had worked on Motorola's 6800 processor left for MOS Technology and designed the 6502. Its great virtue was price. Sold for a fraction of what competing processors cost, it made inexpensive computers practical, and it ended up inside the Apple II, the Commodore PET and later the Commodore 64, and the Atari home computers, while a close derivative of it ran the Nintendo Entertainment System. A whole generation learned to program on machines built around it.

## The Road to the PC

By the late 1970s the field was moving to sixteen bits. Intel's 8086 and its variant the 8088, which had an eight-bit external data bus to reduce system cost, would have been one product among several, but in 1981 IBM chose the 8088 for its Personal Computer. The IBM PC's success, and the market of compatible machines that followed, tied the dominant line of personal computers to Intel's instruction set. Successive Intel processors, from the 80286 and 80386 onward, kept backward compatibility with that lineage, and the architecture that grew from it still runs most desktop and server computers today.

Motorola's 68000, a powerful design with a cleaner internal architecture, went into the original Apple Macintosh, the Commodore Amiga, the Atari ST, and many workstations, and it represented a rival vision of what a personal computer processor should be. In the following decades, reduced-instruction-set designs, including the Arm architecture that began at the British company Acorn in the 1980s, would come to dominate phones and embedded devices.

It is a long way from a four-bit chip with a few thousand transistors to processors containing tens of billions. But the essential idea that Hoff sketched for Busicom, that a single general-purpose processor running a stored program could replace a pile of specialized logic, turned out to be one of the most consequential design decisions in the history of technology. Busicom itself did not last long in the calculator business. The chip it ordered has outlived it by more than half a century.

# The Minicomputer Era: A Retrospective

In 1957 two engineers from MIT's Lincoln Laboratory rented space in a nineteenth-century woolen mill in Maynard, Massachusetts, and started a company to make electronic modules, the plug-in circuit boards that engineers used to build test equipment. Ken Olsen and Harlan Anderson had venture money, but their backers were wary of the word computer. Computers were what IBM made, giant installations sold to governments and corporations, and a start-up proposing to compete with IBM looked like a poor investment. So Digital Equipment Corporation sold modules first. When it finally built a computer, it called it a Programmed Data Processor.

That evasion turned out to be the start of a different kind of computing, smaller, cheaper, more personal, and more hands-on than the mainframe world, which flourished for about three decades before the forces it had helped unleash consumed it.

## Interactive by Temperament

The culture that produced the minicomputer came from a particular machine. At Lincoln Laboratory, Olsen had worked on the TX-0, an experimental transistorized computer built in the late 1950s. Unlike the great batch-processing mainframes, the TX-0 was something a single person could sit at, with a display screen and a light pen, writing and running programs interactively. When it was lent to MIT, students descended on it, and a hands-on style of programming took root that would later be called hacker culture.

DEC's first computer, the PDP-1, delivered around 1960, carried that spirit into a product. It was a fraction of the cost of a mainframe, small enough to fit along one wall, and designed to be used directly by the people who programmed it. One went to MIT, where in 1962 a group of students and staff wrote Spacewar!, two spaceships dueling around a star on the round display. DEC later shipped the game as a diagnostic program, because it exercised the machine so thoroughly.

The PDP-1 sold only modestly. The machine that defined the category came several years later.

## The PDP-8 and the Meaning of Small

The PDP-8, introduced in 1965, was a twelve-bit computer built from transistors on DEC's own modules. It was small enough to sit on a laboratory bench or be mounted in an equipment rack, and its price, in the tens of thousands of dollars, was low enough that a university department, a laboratory, or a factory could buy one from its own budget rather than as a capital decision taken at the top of the organization. The term minicomputer came into use around this time, and it is often said, plausibly, to echo the miniskirt that was then in fashion.

The PDP-8's design was spare. It had a small instruction set and a simple architecture, and it did much of its useful work through its input and output connections. That simplicity was a feature. Engineers could understand the entire machine, and DEC published detailed documentation encouraging customers to connect it to whatever they had. A great many PDP-8s were never seen by the people who used them. They were sold to other manufacturers, known as original equipment manufacturers, who built them into products: typesetting systems for newspapers, laboratory instruments that collected and analyzed data, machine-tool controllers, telephone switching equipment, medical devices. The minicomputer became a component.

That changed what a computer was for. A mainframe was a central resource, guarded by operators and scheduled by committees. A minicomputer might belong to a single research group, run all night on a single experiment, or control a single machine on a factory floor. It brought computing to the point of use.

## The Rivals and the Mill Towns

DEC's success drew competitors, many of them clustered in the same corner of New England, along with others on the West Coast. Hewlett-Packard entered the market with machines meant to control its own test instruments. Data General was founded in 1968 by Edson de Castro and several colleagues who had worked on the PDP-8 at DEC and left after a dispute over a new design. Its Nova, a sixteen-bit machine, was compact and aggressively priced, and Data General sold it with a combative style that DEC's more engineering-minded culture found distasteful. Prime, Wang, Honeywell, Interdata, and others built minicomputers for various niches.

Data General's later race to build a thirty-two-bit machine became the subject of Tracy Kidder's book The Soul of a New Machine, which follows an engineering team through months of grinding, obsessive work on a computer code-named Eagle. The book won a Pulitzer Prize and remains one of the best portraits of what engineering work in that industry felt like: young engineers, impossible schedules, and a fierce sense of ownership over a product that would be obsolete within a few years.

## The PDP-11 and the VAX

DEC's most influential design was the PDP-11, introduced in 1970. It was a sixteen-bit machine with an elegant, regular instruction set: most instructions could use most addressing modes with most registers, a property programmers called orthogonality. All of its components communicated over a single shared bus, the Unibus, which made it easy to add memory and peripherals. The PDP-11 was produced in many models over more than two decades and sold in very large numbers.

Its importance went far beyond sales. Unix grew up on the PDP-11 at Bell Labs, and the C programming language took shape there. Some features of C reflect the machine closely enough that programmers have long debated which ideas came from the hardware. The PDP-11's architecture also influenced later microprocessor designs, and a generation of computer science students learned machine organization on it.

As programs grew, sixteen-bit addressing became a straitjacket. DEC's answer was the VAX, launched with the VAX-11/780 in 1977. It was a thirty-two-bit machine with virtual memory and an extraordinarily rich instruction set, including instructions that did complex things like manipulating character strings or evaluating polynomials in a single step. Its operating system, VMS, was respected for its robustness and clustering, which let several machines share disks and act as a single system. The VAX became the standard computer of university departments and engineering firms, and the 780's performance became a common benchmark unit against which other machines were measured. Through the late 1970s and much of the 1980s, DEC was the second-largest computer company in the world.

## How It Ended

The minicomputer industry was undone by the same logic that created it. Minis had beaten mainframes by being cheaper and closer to the user. Microprocessors did the same thing to minis.

The decline came from two directions at once. From below, personal computers grew steadily more capable, and by the mid-1980s a desktop machine could handle work that had once required a shared minicomputer. From the side came engineering workstations from companies such as Sun Microsystems and Apollo, single-user machines built around commodity microprocessors, running Unix, with high-resolution graphics and network connections. They gave each engineer the power of a VAX on a desk, at a fraction of the cost per user. Networks of PCs and workstations connected to file servers replaced the timeshared minicomputer as the shape of departmental computing.

The RISC processor designs of the 1980s, simpler instruction sets that could be executed very quickly, also undercut the complex instruction sets that minicomputer makers had built their software around. DEC responded with its own fast RISC processor, the Alpha, which was technically impressive. But the company's costs, its sprawling product lines, and its attachment to proprietary systems left it struggling. Ken Olsen had famously expressed skepticism about computers in the home in the late 1970s, a remark often quoted out of context, since he appears to have meant something narrower than how it was later used. Fair or not, the line came to stand for a company that had misjudged where computing was going. Olsen left in 1992, and in 1998 DEC was acquired by Compaq, a personal computer maker that had not existed when the VAX was launched. Compaq was itself absorbed by Hewlett-Packard a few years later. Data General was bought by EMC in the late 1990s. Wang went through bankruptcy. The mill towns of Massachusetts lost much of the industry that had revived them.

## What the Minis Left Behind

It would be a mistake to read the minicomputer as a dead branch. Its legacies run straight into the present.

The minicomputer established the idea that a computer could be owned and operated by a small group, or even an individual, and put to work directly on that group's problems. It made interactive computing normal rather than exotic. Its users built the culture of hacking, of programmers who understood their machines down to the bit level and wrote software for the love of it. It provided the soil in which Unix, C, and much of the internet's early infrastructure grew; many of the first nodes of the ARPANET were connected through small DEC and Honeywell machines. Its architects trained a generation of engineers who went on to design microprocessors, workstations, and operating systems.

And its story is the clearest example of a pattern that has repeated ever since. A new class of machine arrives that is weaker than the incumbents but much cheaper and closer to the people who use it. The incumbents dismiss it, because their best customers do not want it. It improves faster than anyone expects. By the time the incumbents take it seriously, the market has moved. DEC rode that wave against IBM, and then was drowned by the next one.

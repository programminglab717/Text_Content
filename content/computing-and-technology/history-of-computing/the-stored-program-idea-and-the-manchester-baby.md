# The Stored-Program Idea and the Manchester Baby

On a June day in 1948, in a laboratory at the University of Manchester, a small group of engineers watched a glowing pattern of dots on the face of a cathode-ray tube. The dots were the contents of a computer's memory, and for nearly an hour they flickered as the machine worked through a problem by brute force: find the largest proper divisor of a particular number by trying every candidate, one subtraction at a time. Then the pattern froze. The answer was on the screen, and it was correct. The machine was tiny, slow, and almost useless for practical work. It was also the first computer in the world to run a program held in its own electronic memory.

To see why that mattered, it helps to walk through what had been wrong with the computers that came before it, and then through how the Manchester machine actually worked.

## The Problem With Wires

The large electronic calculators built during the Second World War were controlled in ways that kept instructions separate from data. ENIAC was programmed by plugging cables and setting switches; the program was its physical configuration. The Harvard Mark I, an electromechanical giant, read its instructions from a long loop of punched paper tape. In both cases the machine could process numbers at high speed, but its instructions came from a slow, fixed source outside its memory. Changing ENIAC's program took days. Mark I could only go as fast as the tape moved and could not easily jump around within it.

The designers of ENIAC realized this was a crippling limitation even before the machine was finished. Their proposed successor, EDVAC, would hold instructions as numbers in the same memory as its data. In 1945 John von Neumann wrote a description of this design, the First Draft of a Report on the EDVAC, which circulated widely. It described a machine with a central arithmetic unit, a control unit, a memory holding both instructions and data, and input and output. That arrangement is still called the von Neumann architecture, though the name slights Eckert, Mauchly, and others whose ideas it summarized.

In Britain, Alan Turing had arrived at the same idea from a more abstract direction. His 1936 paper on computable numbers had described a theoretical universal machine that read a description of any other machine from its tape and then imitated it. A program, in that picture, was simply data that a universal machine interpreted. After the war Turing designed the Automatic Computing Engine for the National Physical Laboratory, a detailed and ambitious stored-program machine whose construction was slow and troubled.

Everyone agreed the stored program was the right goal. The obstacle was memory. A computer needs to store hundreds or thousands of numbers, read and write any of them in microseconds, and keep them reliably. Nothing that existed in 1945 did all of that.

## Memory on a Screen

Several memory technologies were being tried. One was the mercury delay line, a tube of mercury with a quartz crystal at each end: a pulse of sound sent into one end arrived at the other a short time later, was amplified, and was fed back in, so a train of pulses circulated indefinitely. It worked, but data came around only in sequence, so the machine had to wait for the word it wanted.

Frederic Williams, an engineer who had worked on radar during the war, took a different approach at Manchester. He discovered that a spot of light drawn on a cathode-ray tube leaves a small patch of electric charge on the screen's surface that lingers for a fraction of a second. By drawing either a dot or a short dash, the tube could hold a zero or a one at each position. A metal plate in front of the screen picked up a tiny signal when the beam revisited a spot, revealing what was stored there. Because the charge leaked away, the whole pattern had to be read and rewritten continuously, a process called regeneration. But any spot could be reached immediately by steering the beam, which made this a true random-access memory.

Williams and his colleague Tom Kilburn developed the tube into a store holding a few thousand bits. To prove that it worked under realistic conditions, rather than just holding a static pattern, they needed to subject it to the punishing access patterns of a real computer. So they built the smallest computer they could, with the help of Geoff Tootill. Officially it was the Small-Scale Experimental Machine. Everyone called it the Baby.

## Walking Through the Baby

The Baby's main memory held thirty-two words of thirty-two bits each, on a single Williams tube. Two other tubes held working registers. One was the accumulator, where arithmetic results accumulated. The other held control information: the address of the current instruction and the instruction itself.

Its instruction set had only seven instructions, and the list is short enough to describe completely. One copied a number from memory into the accumulator, but negated it on the way. One stored the accumulator into a memory location. One subtracted a memory location from the accumulator. One tested whether the accumulator was negative and, if so, skipped the next instruction. Two were jumps, one absolute and one relative, which changed where the next instruction would come from. And one stopped the machine.

There was no addition instruction. To add, you subtracted a negative. There was no multiplication or division. Everything had to be built from subtraction and negation, which is why the first program was a deliberate stress test.

The machine ran in a simple cycle, the same one every processor still follows at its core. Fetch: read the word at the address held in the control register and copy it into the instruction register. Decode: split that word into a function code, saying which of the seven operations to perform, and an address field, saying which memory location to use. Execute: carry out the operation, reading or writing memory and updating the accumulator. Then advance the control register to the next instruction and begin again. A jump instruction worked by changing the control register, so the next fetch came from somewhere else. The conditional skip made decisions possible: test the accumulator, and depending on the result, either execute the next instruction, typically a jump back to the top of a loop, or skip past it.

Kilburn's first program found the highest proper factor of two raised to the eighteenth power. The method was crude. Start with a candidate divisor one less than the number. Test whether it divides evenly by subtracting it repeatedly and checking whether the remainder hits exactly zero or goes negative. If it does not divide, reduce the candidate by one and try again. Since the answer was half the number, the machine had to work its way down through a vast number of candidates, each requiring many subtractions. It ran for close to an hour and executed millions of instructions. That was the point: if the memory could survive that without a single error, it was usable.

Programs were entered by hand, one bit at a time, using a panel of switches. Output was read directly from the face of the display tube, where the operator could watch the contents of memory changing. There was no printer and no tape reader.

## Why Instructions as Data Changed Everything

The real power of keeping instructions in memory was not only speed. Once a program is made of numbers stored alongside other numbers, the machine can do arithmetic on its own instructions. Early programmers used this constantly. To step through an array, a program would add one to the address field of an instruction, modifying itself as it ran. The Manchester team soon found this clumsy and introduced a register specifically for modifying addresses, which they called a B-line and which survives in modern machines as the index register.

Programs could also load other programs. A small loader could read instructions from tape into memory and then jump to them. Programs could translate other programs, which is what assemblers and compilers do. The entire layered structure of software, from operating systems to interpreters, depends on the fact that a program is just data a computer can read, write, and generate.

## Cambridge and Afterward

The Baby itself was soon expanded into the Manchester Mark 1, which in turn became the template for the Ferranti Mark 1, one of the first commercially manufactured computers, delivered in 1951.

At Cambridge, Maurice Wilkes had read von Neumann's report and built EDSAC using mercury delay-line memory. It ran its first programs in May 1949, less than a year after the Baby. Where the Baby was a test rig, EDSAC was built to serve, and it quickly became a working tool for scientists across the university. Its users developed many practices that became standard. David Wheeler wrote the initial orders, a small program permanently wired into the machine that read and translated programs from paper tape, a forerunner of the assembler. The Cambridge group built a library of subroutines, worked out how a program could jump into a subroutine and return, and published a book on programming the machine that spread these ideas to other laboratories. Wilkes later recalled realizing, while climbing stairs between the machine room and the tape-punching equipment, that a great deal of his remaining life would be spent finding errors in his own programs.

Within a few years, stored-program computers were running on several continents, with a menagerie of memory technologies: Williams tubes, delay lines, magnetic drums, and eventually magnetic core memory, which displaced all the others. The architecture outlasted every one of them. A smartphone processor still fetches an instruction from memory, decodes it, executes it, and moves on to the next address, only billions of times a second instead of a few hundred. The thirty-two words on the face of the Baby's tube were the beginning of that.

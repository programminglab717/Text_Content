# From the Altair to the IBM PC

The January 1975 issue of Popular Electronics carried on its cover a photograph of a blue-gray box with a row of toggle switches and small red lights across its front panel. The headline announced a project breakthrough: the world's first minicomputer kit to rival commercial models. The machine was the Altair 8800, made by a struggling Albuquerque company called MITS, and it could be bought as a kit for a few hundred dollars. What arrived in the mail was a bag of parts, a circuit board, a case, and instructions. Once assembled, it had no keyboard, no screen, and almost no memory. You programmed it by flipping switches to set binary values one byte at a time, and it answered by blinking its lights.

Thousands of people ordered one anyway. Over the next six years, the hobby those buyers built turned into an industry, and by 1981 the largest computer company in the world felt compelled to join it.

## A Computer for People Who Solder

The Altair was possible because of the microprocessor, a complete central processing unit on a single chip. Intel's 8080, released in 1974, was capable enough to serve as the heart of a real general-purpose computer. Ed Roberts, who ran MITS, negotiated a low price for the chips in quantity and designed the Altair around one, betting that hobbyists who had been building radios and calculators would want a computer of their own.

He was right, to a degree that overwhelmed MITS. Orders poured in faster than the company could fill them. But the bare machine was nearly useless until its owners extended it. The Altair's internal connections were arranged as a bus of one hundred lines, and expansion cards plugged into it. Other companies began making memory boards, serial interfaces for teletypes and terminals, and cassette tape interfaces for storing programs. This bus, later standardized as S-100, became the foundation of an ecosystem of compatible hardware from many small manufacturers.

Software came from outside too. Two young men in Massachusetts, Paul Allen and Bill Gates, saw the magazine cover and contacted MITS claiming to have a version of the BASIC programming language for the 8080. They did not yet, but they wrote one, partly on a simulator running on a larger computer, and Allen flew to Albuquerque to demonstrate it. It worked on the first try, or close enough. They formed a partnership to sell it, which they called Micro-Soft.

When hobbyists started passing copies of Altair BASIC around for free, Gates wrote an open letter to hobbyists in early 1976, arguing that copying software without paying was theft and would prevent anyone from writing good programs for these machines. The letter was received with considerable hostility in a community that had grown up sharing everything, and it marked an early line in an argument about software as property that has never fully ended.

## The Homebrew Computer Club

In March 1975, a group of enthusiasts met in a garage in Menlo Park, California, to talk about the Altair and about building computers of their own. The Homebrew Computer Club grew quickly and soon moved to a larger auditorium at the Stanford Linear Accelerator Center. Its meetings had a characteristic structure: a mapping session where people announced what they were working on or looking for, a random-access period where members milled around trading parts, schematics, and programs, and demonstrations of whatever someone had built.

The club mixed engineers from Silicon Valley's electronics firms, students, counterculture activists who saw personal computers as a tool to take power away from institutions, and people who simply loved electronics. Lee Felsenstein, who moderated many of the meetings, would go on to design the Osborne 1 portable computer. Dozens of companies came out of its membership.

The most famous was Apple. Steve Wozniak, an engineer at Hewlett-Packard, attended the early meetings and designed a computer board that was strikingly efficient in its use of chips. His friend Steve Jobs persuaded him to sell it. The Apple I, sold in 1976 as an assembled circuit board without a case, was modest. The Apple II, released the following year, was something else.

## 1977 and the Appliance Computer

Three machines launched in 1977 changed who could own a computer. The Apple II, the Commodore PET, and the TRS-80 from Tandy's Radio Shack stores were sold assembled, in cases, with keyboards, ready to plug into a monitor or television and use. They were not kits for hobbyists. They were appliances, or at least they aimed to be.

Each took a different approach. The PET came as a single unit with a built-in monitor and a cassette drive. The TRS-80 benefited from Radio Shack's enormous network of retail stores across the United States, which put a computer within driving distance of almost everyone. The Apple II was the most expensive and the most expandable, with color graphics, sound, and eight internal slots that let users add cards for disk drives, printers, and more. Its open design invited other companies to build for it.

What these machines lacked, at first, was a compelling reason for someone who was not interested in computers to buy one. That reason arrived in 1979 in the form of VisiCalc, a program written by Dan Bricklin and Bob Frankston. It was the first electronic spreadsheet: a grid of cells in which numbers and formulas could be entered, and every dependent figure recalculated instantly whenever an input changed. Anyone who had ever revised a budget or financial forecast by hand, erasing and recalculating column after column, understood immediately what it meant. Business people began buying Apple IIs specifically to run VisiCalc. The phrase killer application came into use to describe software so useful that it sold the hardware.

Meanwhile a common operating system emerged for business-oriented machines based on Intel and Zilog processors. CP/M, written by Gary Kildall of Digital Research, provided a standard way for programs to read and write disks and talk to terminals, so that software written for one CP/M machine could run on another with little change. By the end of the decade, dozens of manufacturers sold CP/M computers, and programs such as the word processor WordStar and the database dBase ran on all of them.

## IBM Enters

IBM watched this growing market with increasing concern. Its own development process, built for mainframes, typically took years. A small team in Boca Raton, Florida, under William Lowe and then Don Estridge, was given permission to build a personal computer quickly, which meant breaking with company habits. Rather than designing everything internally, the team used off-the-shelf parts: an Intel 8088 processor, standard memory chips, and expansion slots documented so that other companies could build cards for them. IBM published the technical details of the machine, including a listing of the code in its basic input/output system, or BIOS.

For an operating system, IBM approached Microsoft. Microsoft did not have one either, so it acquired a CP/M-like system called QDOS from a Seattle company, adapted it, and licensed it to IBM as PC DOS. Crucially, Microsoft kept the right to license the same system to other manufacturers under the name MS-DOS. That clause, which IBM did not regard as important at the time, would eventually make Microsoft more valuable than IBM.

The IBM Personal Computer was announced in August 1981. It was not technically remarkable. What it had was IBM's name, which told corporate purchasing departments that personal computers were now a legitimate business tool. Sales exceeded IBM's expectations by a wide margin. Software companies rushed to write for it; Lotus 1-2-3, a spreadsheet that took advantage of the PC's larger memory, became its killer application. Time magazine chose the personal computer as its Machine of the Year for 1982, in place of the usual Person of the Year.

## The Clones

IBM's open design contained a vulnerability. Every part of the PC could be bought from someone else except the BIOS, which IBM owned. Copying it directly would infringe IBM's copyright. But if a company could write a new BIOS that behaved identically without copying IBM's code, it could build a machine that ran all PC software.

Compaq did exactly that, using a clean-room process in which one group of engineers studied IBM's BIOS and wrote a description of its behavior, and a separate group, who had never seen IBM's code, wrote new code to match the description. The Compaq Portable, a heavy suitcase-sized machine, appeared in the early 1980s and ran PC software faithfully. Soon companies such as Phoenix Technologies were selling compatible BIOS code to anyone who wanted to build a clone. A flood of manufacturers followed, many in Taiwan and elsewhere in Asia, and prices fell steadily.

IBM gradually lost control of the platform it had created. The standard became the IBM-compatible PC, defined less by IBM than by Intel's processors and Microsoft's operating system. Outside the United States, other paths flourished for a while: Britain had the Sinclair ZX Spectrum and the BBC Micro, Commodore's 64 sold in enormous numbers in many countries, and Japan developed its own domestic platforms. Apple took a different direction with the Macintosh. But the dominant form of the personal computer for the next several decades had been fixed in about six years, between a magazine cover in January 1975 and a product announcement in August 1981, by a mix of hobbyists, opportunists, and one very large company that briefly decided to behave like a small one.

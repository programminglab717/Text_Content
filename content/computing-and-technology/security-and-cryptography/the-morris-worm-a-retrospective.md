# The Morris Worm, a Retrospective

On the evening of November 2, 1988, system administrators at universities and research labs across the United States began to notice their computers slowing down. Load averages climbed. Processes they did not recognize multiplied in the process tables. Machines that were killed and restarted were soon bogged down again. By the early hours of the next morning, a large share of the computers on the young internet were either crippled or had been deliberately disconnected by their operators in an attempt to stop whatever was spreading. People who tried to warn one another by email found that the mail system itself was part of the problem.

What was spreading was a self-replicating program, written by a twenty-three-year-old graduate student at Cornell named Robert Tappan Morris. It became known as the Morris worm, and it is usually described as the first worm to attract widespread attention on the internet. Looking back at it now is worthwhile not because its techniques were especially sophisticated, but because nearly every theme of the following decades of computer security was present in it in embryonic form: software flaws, weak passwords, excessive trust between systems, monoculture, the difficulty of coordinating a response, and an unresolved argument about how to treat the people responsible.

## The Network It Found

The internet of 1988 was a small and trusting place. It connected universities, government research labs, and a few companies, numbering in the tens of thousands of machines. Most users knew, at least by reputation, many of the other people on the network. Security was not absent, but it was not a primary design concern for most systems. Administrators were researchers and graduate students who often had other jobs. Networked services were configured for convenience, so that colleagues could move between machines easily.

A large fraction of these computers ran variants of the Berkeley Software Distribution of Unix, on hardware from a small number of vendors, notably Digital Equipment Corporation's VAX machines and workstations from Sun Microsystems. That uniformity made the network easy to administer and easy to share software across. It also meant that a flaw in one common program was present on a great many machines at once.

## How It Spread

The worm used several independent methods to move from machine to machine, which made it resilient: closing one door did not stop it. Described at a conceptual level, these methods map neatly onto categories of weakness that remain familiar.

One method abused a debugging feature in the widely used mail delivery program, sendmail. The feature had been left enabled in many installations and allowed a remote party to have the receiving machine execute commands in a way it should never have permitted. It was, in essence, a development convenience shipped into production.

Another exploited a flaw in the finger service, a small program that reported information about users on a machine. The service read input into a fixed-size area of memory without checking its length. Sending it carefully constructed input that overflowed that area let the worm take control of the program. This was one of the earliest widely noticed uses of a buffer overflow against a network service, and memory safety flaws of the same broad kind would go on to be among the most persistent sources of vulnerabilities for decades afterward.

A third method relied on trust relationships between machines. Unix systems of the time could be configured so that a user logged in on one machine could run commands on another without typing a password, because the second machine trusted the first. Once the worm controlled one machine, it looked for these relationships and followed them.

To widen its reach further, the worm attempted to guess user passwords, using variations on account names and a list of a few hundred common words. That it found success this way is a reminder that weak passwords have been a problem for as long as there have been passwords. Accounts whose passwords it cracked gave it new trust relationships to follow.

## The Mistake That Made It a Disaster

By most accounts, including the case his defense made at trial, Morris had not intended to cause damage. The worm carried no destructive payload. It did not delete files or steal information. Its apparent purpose was to spread quietly and, in doing so, perhaps to demonstrate the extent of the security problems it exploited or to gauge the size of the network.

What turned it into a disaster was its handling of reinfection. A worm that copies itself onto the same machine repeatedly will consume more and more of that machine's resources, so the program was designed to check whether a copy was already running. But Morris apparently worried that administrators could defeat the worm simply by faking that signal. So the program was written to ignore the answer some of the time, roughly one time in seven, and install itself anyway. On a network as densely connected as the one it found, that ratio was far too high. Machines were infected again and again, each new copy consuming processor time, until they slowed to uselessness. A program designed to be inconspicuous became the most conspicuous thing on the internet.

The lesson about unintended consequences in self-replicating systems was not lost on anyone. Small parameters in code that copies itself across a network do not stay small.

## The Response

The response was improvised by the people who happened to be awake and knew how to read machine code. Groups at the University of California at Berkeley and at the Massachusetts Institute of Technology, along with others, captured copies of the worm, disassembled it, and worked out how it spread, largely within a day or two. They shared findings through mailing lists and phone calls, and published fixes for the vulnerable programs. Eugene Spafford at Purdue University wrote a detailed public analysis that became a standard reference. Within a few days the worm had been contained, though cleaning up took longer.

The coordination was impressive given the circumstances, but it was also fragile. Many sites disconnected from the network entirely, which protected them but also cut them off from the warnings and fixes being circulated. Communication depended on personal contacts. Nobody was formally responsible for coordinating a response to an event that affected the whole network.

That gap produced the most lasting institutional legacy of the worm. The Defense Advanced Research Projects Agency funded the creation of the Computer Emergency Response Team Coordination Center at Carnegie Mellon University's Software Engineering Institute within weeks. It was designed to be a central point of contact for reporting and responding to security incidents and vulnerabilities, and its model, a dedicated team that coordinates among affected parties, spread worldwide. Today many organizations, governments, and industries operate their own computer security incident response teams, a structure whose lineage runs back to the night of November 2.

## The Prosecution

Morris was identified fairly quickly. He was indicted under the Computer Fraud and Abuse Act, a federal law passed only two years earlier, and became the first person convicted by a jury under it. He was sentenced to probation, community service, and a fine, rather than prison.

The case divided people. Some argued that he had done the network a service by exposing flaws that were already there, and that the damage came from a bug rather than malice. Others argued that intentionally releasing self-replicating code onto computers one has no authority to use is wrong whatever its intended effect, and that the cost to thousands of administrators who lost days of work was real. An added irony drew public attention: his father, also named Robert Morris, was a prominent computer security researcher at the National Security Agency who had earlier helped develop parts of Unix itself.

The questions raised by the case, about where security research ends and unauthorized access begins, and how intent should weigh against consequences, have never been fully settled. They reappear whenever a researcher probes systems they do not own, and they shaped the long debates over computer crime law and vulnerability disclosure that followed. Morris himself went on to a distinguished career, becoming a professor at MIT and a co-founder of a well-known startup accelerator.

## What It Left Behind

In hindsight, the Morris worm reads like a syllabus for the following thirty-five years. Its debugging-mode abuse anticipated countless incidents caused by insecure defaults and forgotten developer features. Its buffer overflow anticipated the long struggle with memory safety in systems software. Its use of trust relationships anticipated lateral movement through flat internal networks, the problem that zero-trust architectures would eventually set out to address. Its password guessing anticipated the endless cycle of credential attacks. The monoculture that let it spread so far anticipated later worms that spread through millions of machines running the same software.

The worm also left behind a cultural shift. Before it, many people on the network treated security as a minor concern for a community of colleagues. Afterward, it was clear that the internet was a place where a single program, written by one person and released from one machine, could affect everyone at once. The network has grown by many orders of magnitude since then, and its defenders are far more numerous and professional. But the basic observation of that November night has held up: on a connected network, everyone's security depends in part on everyone else's, and the weakest common configuration sets the terms for all.

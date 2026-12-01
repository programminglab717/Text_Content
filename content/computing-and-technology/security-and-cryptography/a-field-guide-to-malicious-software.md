# A Field Guide to Malicious Software

A small accounting firm opens on a Monday to find that every file on the shared drive has a strange new extension and cannot be opened. A note sits on each desktop explaining that the files have been encrypted and naming a price. A hospital's laptops begin to slow down for no obvious reason, and network logs show them talking at odd hours to a server on the other side of the world. A home user notices that the browser's search page has changed and refuses to change back. These are three very different situations, and all three would be described in casual conversation with the same word: a virus.

The word is almost always wrong, and the imprecision matters. Malicious software, or malware, comes in families that differ in how they arrive, how they spread, what they are for, and how they are best resisted. A defender who can tell them apart can make better decisions about where to spend effort. What follows is a field guide in the naturalist's sense: a way of recognizing the major types by their behavior and habits, written from the point of view of someone trying to keep them out and recover from them, not someone trying to build them.

## Classifying by How It Spreads

One useful way to sort malware is by its method of propagation, because that determines how quickly an infection can grow and what kind of barrier will stop it.

A virus, in the strict sense, is code that attaches itself to another program or document and spreads when that host is run or opened. The analogy to biology is deliberate. A virus needs a host and cannot travel on its own; it rides along when a person copies an infected file, shares a disk, or opens an attachment. Classic computer viruses of the floppy disk era spread this way, hopping from machine to machine as people passed disks around. Macro viruses later did the same through documents, hiding in the small programs that office software allowed documents to contain. Because viruses depend on human action to move, their spread tends to follow social patterns.

A worm needs no host and no human help. It is a self-contained program that copies itself across a network by exploiting some weakness in the systems it reaches, then uses each new machine as a base to reach more. Worms can spread with terrifying speed because their growth is limited only by the number of vulnerable machines they can find, not by how often people exchange files. Several worms in the early 2000s infected huge numbers of internet-connected machines within hours, and one in particular is remembered for having saturated much of its vulnerable population in a matter of minutes. The defense against worms is primarily about reducing the vulnerable population in advance: patching, closing unnecessary network services, and segmenting networks so that a compromise in one place cannot reach everywhere.

A trojan, named after the wooden horse, is a program that presents itself as something desirable while carrying something harmful. A free game, a cracked copy of commercial software, a fake browser update, a utility that promises to speed up your computer. Trojans do not usually spread on their own at all; they rely on persuading someone to install them. That makes them a social problem as much as a technical one, and the defenses include both technical controls, such as restricting which software can be installed, and education about where software should come from.

These categories blur in practice. Many modern threats combine methods, arriving as a trojan through a deceptive email and then behaving like a worm once inside a network. But the distinction remains useful because it maps onto distinct defensive questions: what can a person be tricked into running, and what can spread without anyone doing anything at all?

## Classifying by What It Does

The other axis of classification is purpose. Whatever its means of arrival, malware is installed to accomplish something, and the something has shifted over the decades from vandalism and bragging toward organized profit and espionage.

Ransomware is the type that has dominated headlines in recent years. It encrypts the victim's files, or sometimes whole systems, and demands payment for the key. Later variants added a second lever: copying sensitive data out before encrypting it, then threatening to publish it if the ransom is not paid. This means that good backups, while still essential, no longer fully neutralize the threat, because restoring your files does not un-steal them. Ransomware groups often operate as businesses, with developers renting their tools to affiliates who carry out intrusions in exchange for a share of the proceeds.

Spyware watches. It may record keystrokes to capture passwords, take screenshots, harvest saved credentials from browsers, read messages, or track location. Some spyware is crude and opportunistic; some is highly sophisticated commercial surveillance software sold to governments and aimed at specific individuals such as journalists and activists. Information stealers, a common commodity category, specialize in quickly sweeping a machine for saved passwords, browser session tokens, and cryptocurrency wallets, then sending everything home and often deleting themselves.

Adware and its close cousin, the browser hijacker, are the low end of the spectrum. They inject advertisements, redirect searches, or change browser settings to generate revenue for their authors. They are often more annoying than dangerous, but they degrade a system, frequently arrive bundled with other software the user did intend to install, and sometimes serve as a foothold for worse things.

Bots turn the infected machine into a remotely controlled resource. A collection of them, a botnet, can be directed by its operator to send spam, overwhelm websites with traffic in denial-of-service attacks, guess passwords on other systems, or mine cryptocurrency. Internet-connected cameras, routers, and other small devices with weak default passwords have been recruited into very large botnets, because they are numerous, rarely updated, and seldom monitored by their owners.

Cryptominers quietly use the victim's processor or graphics hardware to generate cryptocurrency for the attacker. The usual symptom is a machine that runs hot and slow, and an electricity bill or cloud computing invoice that rises for no obvious reason.

Wipers look like ransomware but have no intention of ever restoring anything. Their goal is destruction, and they have been associated with sabotage in geopolitical conflicts, sometimes disguised as criminal ransomware to muddy attribution.

## Classifying by How It Hides

A third family of traits concerns persistence and concealment: how malware survives a reboot and avoids being noticed.

A rootkit is software designed to hide the presence of other malicious components by subverting the operating system itself, so that ordinary tools such as file listings and process monitors are fed false information. Rootkits that operate in the kernel, or even below it in firmware, can be extremely difficult to detect from inside the infected system. The reliable response to a suspected deep rootkit is usually not cleaning but rebuilding: wiping the system and reinstalling from known-good media.

A backdoor is any mechanism that lets an attacker return to a system while bypassing normal authentication. It might be a hidden user account, a modified service, or a small program waiting for a specific signal. Many intrusions involve installing several backdoors so that removing one does not lock the attacker out.

Fileless malware avoids writing a conventional executable to disk at all, instead living in memory or abusing legitimate administrative tools already present on the system. This makes it harder for defenses that scan files to notice, and has pushed defenders toward watching behavior rather than inspecting files.

Loaders and droppers are small first-stage programs whose job is simply to get a foothold and then fetch the real payload. Much criminal malware today is delivered in stages this way, with access to compromised machines bought and sold between groups who specialize in different parts of the operation.

## What This Means for Defense

The variety in this field guide might suggest that each type needs its own specialized countermeasure. In practice, a fairly small set of habits disrupts most of them, because most malware relies on the same few openings.

Keeping software updated closes the vulnerabilities that worms and many intrusion tools exploit. Restricting administrative privileges limits what a trojan can do once it runs; a program running as an ordinary user cannot easily install a kernel rootkit. Multi-factor authentication blunts the value of stolen passwords, which is much of what spyware and information stealers collect. Network segmentation keeps a compromise in one corner from spreading everywhere. Application allowlisting, where only approved programs can run, defeats a large share of trojans outright. Monitoring for unusual behavior, such as a word processor launching a command shell or a workstation suddenly reading thousands of files a minute, catches threats that signature-based scanning misses.

And for the families whose aim is to destroy or hold data hostage, the deciding factor is recovery. Offline or immutable backups, tested regularly, turn ransomware and wipers from catastrophes into very bad weeks.

Antivirus software, whatever its name suggests, is no longer mainly about viruses in the strict sense. Modern endpoint protection watches behavior, checks reputation, and reports to a central console where people can investigate. It remains valuable, but it is one layer among several, not a shield that makes the others unnecessary.

## A Moving Population

Any field guide to malware is a snapshot. The families described here have been stable for a long time, but the species within them change constantly as authors adapt to defenses, and the economics shift as new forms of payment and new kinds of targets appear. What stays constant is the shape of the problem. Malicious code needs a way in, a way to stay, and a reason to be there. Most defensive work comes down to narrowing the first, watching for the second, and making the third less profitable than it used to be.

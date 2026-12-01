# Why Secure Randomness Is So Hard to Get

In the lobby of a San Francisco office belonging to a large internet infrastructure company, there is a wall of lava lamps. Visitors tend to assume it is decoration, a bit of whimsy in a building full of engineers. It is that, but it is also wired into the company's security systems. A camera watches the lamps, and the constantly shifting blobs of wax, along with the shadows of people walking past and the flicker of the lighting, become a stream of unpredictable numbers. Those numbers are mixed into the randomness used to generate cryptographic keys.

Nobody strictly needs lava lamps to do this. Modern computers have better ways to gather unpredictability. But the wall makes visible a problem that is usually hidden: computers are machines designed to be predictable, and cryptography depends on things that are not. Every encryption key, every session token, every password reset link, and every digital signature rests on numbers that an attacker must be unable to guess. When that randomness fails, the most carefully designed cryptography collapses with it, quietly and often without anyone noticing for years.

## Why Cryptography Needs Unpredictability

Most people meet randomness through games and simulations, where the requirement is statistical. A shuffled deck of cards in a computer game should produce every arrangement with roughly equal frequency, and a simulation of weather or traffic needs numbers that behave like samples from a distribution. For these purposes, the numbers only need to look random under statistical tests.

Cryptography demands something stronger: unpredictability against an adversary. It is not enough that the numbers pass statistical tests. Someone who knows exactly how they were produced, who has seen many previous outputs, and who has enormous computing power should still be unable to predict the next output or reconstruct earlier ones. A sequence can look perfectly random by every statistical measure and still be completely predictable to someone who knows the formula and the starting point.

The reason this matters so much is that cryptographic secrets are, at bottom, random numbers. A 128-bit encryption key is secure because there are two to the 128 possible keys and the attacker has no better strategy than trying them. If the key was generated from a process that could only produce, say, a few thousand different values, the attacker tries those few thousand and is done. The length of the key becomes irrelevant. What matters is how many possibilities the generation process could actually have produced, which is a measure called entropy.

## Deterministic Machines, Random Outputs

A computer following instructions is deterministic. Given the same program and the same inputs, it produces the same outputs. This is a property engineers work hard to guarantee, and it is precisely the opposite of what randomness requires. The mathematician John von Neumann, who worked on some of the earliest computers and used random numbers extensively for simulations, made a famous quip that anyone who considers arithmetical methods of producing random digits is in a state of sin.

The practical solution has two parts. First, gather genuine unpredictability from the physical world, which computers are surrounded by even if they do not contain it naturally. The precise timing of keystrokes and mouse movements, the arrival times of network packets, tiny variations in disk access times, electrical noise in circuits, and thermal effects in semiconductors all contain some amount of unpredictability. None of these sources is perfect individually; keystroke timing, for example, is far from uniformly random. But collected and combined, they provide raw material that an attacker cannot reproduce.

Second, feed that raw material into a cryptographically secure pseudorandom number generator. A pseudorandom generator is a deterministic algorithm that takes a short seed and stretches it into a long stream of output. Ordinary pseudorandom generators, such as those used in many programming language standard libraries for simulations, are fast and statistically good but often predictable: observing a modest amount of output can reveal the internal state and with it all future output. A cryptographically secure generator is built from components such as hash functions or block ciphers so that, as long as its seed contains enough entropy and stays secret, its output is computationally indistinguishable from true randomness and its state cannot be recovered from what it emits.

Operating systems perform both parts of this job. They maintain an entropy pool fed by hardware events, use it to seed a secure generator, and reseed regularly. Programs ask the operating system for random bytes through dedicated interfaces rather than building their own generators. Many modern processors also include hardware random number generators that sample electrical noise directly, and operating systems typically mix these into their pools rather than trusting any single source completely.

## When Randomness Failed

The history of applied cryptography includes a long list of failures traced not to broken algorithms but to bad randomness, and the stories are instructive precisely because the cryptography itself was usually fine.

In the mid-1990s, two graduate students at Berkeley, Ian Goldberg and David Wagner, examined how an early version of the Netscape browser generated keys for its secure connections. The seed came from the time of day and a pair of process identifiers, values that an attacker could estimate closely. The space of possible seeds was small enough to search quickly, which meant the encryption protecting connections could be undone in minutes, regardless of key length.

In 2008, a maintainer of the Debian Linux distribution changed a line in the OpenSSL library to silence a warning from a code analysis tool. The line was, in fact, the one that mixed most of the gathered entropy into the generator. For about two years, keys generated on affected systems depended on little more than the process identifier, which on those systems could take only tens of thousands of values. Every cryptographic key made on those machines during that period, including keys used to log in to servers remotely, was drawn from a small, enumerable set. The fix required not just patching the software but finding and replacing every key it had created.

Around 2010, a group of researchers showed that a major game console manufacturer had made a mistake in the digital signature scheme protecting its system software. The signature algorithm in use required a fresh random value for every signature. The manufacturer used the same value each time. With two signatures sharing that value, simple algebra recovered the private signing key, allowing anyone to sign software as if they were the manufacturer. The algorithm was sound; the randomness was absent.

Researchers who later scanned the internet for public keys found that a noticeable number of devices, mostly small embedded systems such as routers and network appliances, had generated keys that shared factors with other devices' keys, which made those keys trivially breakable. The cause was devices generating keys immediately after first boot, before they had collected enough entropy, so that many identical devices started from nearly identical states.

There have also been worries about deliberate weakness. One pseudorandom generator standardized by the United States National Institute of Standards and Technology in the mid-2000s, based on elliptic curves, drew suspicion from cryptographers almost immediately because of its structure, which would allow anyone who knew a secret relationship between its constants to predict its output. After documents leaked in 2013 suggested that an intelligence agency had promoted it, the standards body withdrew its recommendation. The episode reinforced a principle that cryptographers already held: the design of a random generator, including the origin of every constant, needs to be transparent and justified.

## How to Get It Right

The lessons from these failures converge on a short list of practices.

Use the operating system's cryptographic random interface rather than any general-purpose library function or homemade scheme. The standard library generator in many languages is designed for simulations and is not appropriate for keys, tokens, or anything an attacker might want to predict. Most languages now offer a clearly named alternative intended for security purposes.

Be careful about early boot and virtual machines. A freshly started device, or a virtual machine cloned from a snapshot, may not yet have accumulated enough entropy, or may share its generator state with every other clone. Modern operating systems handle this better than older ones, often by blocking requests until the generator has been properly seeded, but embedded devices and unusual environments still deserve scrutiny.

Prefer algorithms that are robust to weak randomness where possible. The signature failure described above prompted wider adoption of deterministic signature variants, which derive the per-signature value from the private key and the message using a hash function, so that a broken random generator cannot leak the key through repeated values.

And do not attempt to invent a new generator. Producing output that looks random is easy. Producing output that remains unpredictable to a determined, well-equipped adversary is a specialist problem with a long record of subtle failure.

## Unpredictability as Infrastructure

Randomness is the least visible part of cryptography. Users never see it, developers rarely think about it, and when it works it leaves no trace. A key generated from good randomness looks exactly like a key generated from bad randomness. Only the attacker who knows where to look can tell the difference, which is why these failures so often went unnoticed for long periods. The lava lamps in the lobby are a pleasant reminder that behind every secure connection there is a small act of drawing on the world's disorder, and that a machine built for order has to reach outside itself to find it.

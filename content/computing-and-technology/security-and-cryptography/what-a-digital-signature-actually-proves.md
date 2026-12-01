# What a Digital Signature Actually Proves

Sometime last night, your phone probably downloaded a piece of software. It might have been an operating system update or a new version of an app. It arrived over networks you do not control, passed through servers you have never heard of, and was installed while you slept. Before installing it, though, your phone checked something: a small block of data attached to the update, which it verified against a key it already trusted. If the check had failed, if even a single bit of the update had been altered somewhere along the way, the phone would have refused to install it.

That block of data was a digital signature, and the quiet check it enabled is one of the most consequential routines in computing. Digital signatures protect software updates, secure web connections, financial transactions, legal documents, email, and the identity of devices themselves. They are often described as the electronic equivalent of a handwritten signature, and the analogy is useful up to a point. Past that point, it becomes misleading in ways that matter. Understanding what a digital signature actually establishes, and what it leaves unproven, is the key to using them well.

## The Shape of the Mechanism

A digital signature scheme relies on a pair of mathematically linked keys. One, the private key, is kept secret by its owner. The other, the public key, can be shared with anyone. The scheme provides two operations. Signing takes a message and the private key and produces a signature. Verifying takes the message, the signature, and the public key, and answers yes or no: was this signature produced on exactly this message by the holder of the matching private key?

The crucial asymmetry is that verifying requires only public information, while signing requires the secret. Anyone in the world can check a signature, but only the key holder can create one. Several mathematical constructions achieve this, based on problems such as factoring large numbers or computing discrete logarithms on elliptic curves, and the details differ considerably between them. What they share is the guarantee that, without the private key, producing a valid signature on any new message is computationally infeasible, even for someone who has seen many valid signatures on other messages.

In practice, signature algorithms almost never operate on a whole document directly. They first compute a cryptographic hash of the message, a short fixed-size fingerprint, and then sign that. This is efficient, since a gigabyte update produces the same size hash as a one-line email, but it means the security of every signature depends on the hash function too. If someone could find two different documents with the same hash, a signature on one would be equally valid for the other. That is exactly why weaknesses in older hash functions caused such concern, and why the transition away from them was treated as urgent.

## Three Things a Signature Establishes

A valid signature gives the verifier three related assurances.

The first is integrity. The message has not been changed since it was signed. A single altered character produces a completely different hash, and the signature no longer verifies. This is the property your phone relies on with updates: whatever path the software took, it arrived unmodified.

The second is authenticity of origin. The signature was produced by someone holding the private key that corresponds to the public key used for verification. If you know whose public key that is, you know who signed.

The third, often called non-repudiation, is that the signer cannot plausibly deny having signed, because nobody else could have produced the signature. This distinguishes digital signatures from a related tool, the message authentication code, which also provides integrity and authenticity but uses a single shared secret key. With a shared key, either party could have produced the code, so it proves to the recipient that the message came from the other party, but cannot prove that to a third party. A signature, created with a key only one party holds, can be shown to anyone.

## What a Signature Does Not Prove

Each of those assurances comes with an important qualification, and most real-world failures of signatures happen in the gaps.

A signature proves that a particular private key was used. It does not, on its own, prove which person or organization holds that key. That link has to be established separately. When you verify a signature using a public key, everything depends on how you came to believe that key belongs to the party you think it does. Your phone trusts update signatures because the manufacturer's public key was built into it at the factory. Web browsers trust website signatures through certificates, which are themselves signed statements by certificate authorities binding a public key to a domain name, with the authorities' own keys built into the browser. In smaller communities, people verify keys by comparing fingerprints in person or through channels they already trust. However it is done, the signature is only as meaningful as this binding between key and identity.

A signature also does not prove that the key holder intended to sign, or understood what they were signing. If a private key is stolen, the thief's signatures are indistinguishable from the owner's. If malware on a computer feeds a different document to the signing software than the one displayed on screen, the owner signs something they never saw. Non-repudiation in the strict cryptographic sense is therefore weaker than it sounds. A signature shows that the key was used, and the question of whether that use can be attributed to a person is a matter of how well the key was protected, which is a question of security practice and sometimes of law rather than mathematics.

Nor does a signature say anything about when it was made, unless a time is included in the signed data and that time can itself be trusted. This matters when keys are compromised or expire. If a key is revoked today because it was stolen, are signatures made with it last year still valid? Without independent evidence of timing, there is no way to tell whether a given signature predates the theft. Trusted timestamping services address this by signing a statement that a particular hash existed at a particular moment, giving long-lived signatures a verifiable place in time.

Finally, a signature proves nothing about whether the signed content is good. Malware signed with a legitimate developer's stolen key verifies perfectly. A malicious update pushed through a compromised build system and signed by the genuine signing process verifies perfectly too. Signatures guarantee that content came from a source unaltered; they do not guarantee that the source was trustworthy or uncompromised.

## Protecting the Private Key

Because everything depends on the secrecy of the private key, the operational practices around signing keys are as important as the mathematics. High-value keys, such as those used by operating system vendors to sign updates or by certificate authorities to sign certificates, are typically generated and stored inside hardware security modules: tamper-resistant devices that perform signing operations internally and are designed never to release the key itself. Access to them is controlled by multiple people, audited, and sometimes requires physical presence in a secured room. The most important root keys may be kept offline entirely, brought out only for rare ceremonies.

For individuals, the same principle appears in smaller form. Security keys and the secure hardware inside modern phones hold signing keys that cannot be exported, so that even malware on the device cannot copy them, only request signatures while it has control. Passkeys work this way, signing a fresh challenge from a website each time you log in.

Revocation is the backstop when protection fails. Certificate systems maintain lists or online services that report which certificates should no longer be trusted, and software update systems can include mechanisms for rotating keys. Revocation is notoriously difficult to make fast and reliable at internet scale, which is one reason the trend has been toward short-lived certificates that expire quickly on their own.

## Digital Versus Electronic Signatures

Legal systems use the phrase electronic signature for a much broader category than cryptographers mean by digital signature. Typing your name at the bottom of an email, clicking a button that says "I agree," or drawing a squiggle on a tablet can all count as electronic signatures under many laws, depending on context and intent. None of these involves any cryptography. Their legal force comes from evidence of intent and from the surrounding process, such as records of who was logged in and when.

Cryptographic digital signatures can serve as particularly strong electronic signatures, and some legal frameworks give special status to signatures made with qualified certificates and protected keys. But the two concepts are different, and confusing them leads to misplaced confidence in both directions. A clicked button on a well-run platform may be legally binding without any cryptography, and a perfectly valid cryptographic signature may carry little legal weight if nobody can show who controlled the key.

## A Small Block With a Long Reach

The signature attached to last night's update is a few dozen or a few hundred bytes. It made one narrow claim: these exact bytes were approved by whoever holds a particular private key. The surrounding system, the key built into the phone at the factory, the hardware module guarding the manufacturer's private key, the processes that decide what gets signed, turned that narrow claim into a reason to trust the update. Digital signatures are extraordinarily strong at what they do. The art of using them lies in remembering how precisely limited that is, and in building the rest of the system so that the gaps are covered.

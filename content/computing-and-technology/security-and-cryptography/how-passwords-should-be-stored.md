# How Passwords Should Be Stored

Somewhere in a database belonging to a service you signed up for years ago, there is a row with your email address in it and, next to it, something derived from your password. What exactly sits in that second column decides what happens on the day that database is copied by someone who should not have it. If the column holds your password in plain text, the thief has it immediately, and if you reused it elsewhere, they have those accounts too. If it holds something better, the thief has a long and expensive job ahead of them, and with luck they never finish it.

The history of password storage is largely a history of people discovering, usually after a breach, that the second column held something worse than they thought. The good news is that the right answer has been known for a long time and is not complicated. It is worth walking through how it is built, step by step, because each step exists to defeat a specific way the previous step fails.

## Step One: Never Keep the Password

The first insight is that a login system does not actually need to know your password. It only needs to be able to check whether the thing you just typed is the same as the thing you typed when you registered. Those are different requirements, and the second can be met without storing anything that could be turned back into the original.

A one-way function does the job. At registration, the system runs your password through the function and stores the result. At login, it runs whatever you typed through the same function and compares the two outputs. If they match, the passwords matched. The stored value cannot be reversed to recover the password, so a stolen database does not hand over the passwords directly.

Early Unix systems understood this decades ago, storing the output of a function built on a block cipher rather than the passwords themselves. Many later web applications forgot, and stored passwords in plain text or with reversible encryption, which is nearly as bad: if the application can decrypt the passwords, so can anyone who steals the application's key along with the data, and those two things are usually stored near each other.

## Step Two: Why a Plain Hash Is Not Enough

The obvious one-way function to reach for is a cryptographic hash such as SHA-256. It is irreversible in the sense that matters: nobody can compute a password from its hash directly. But that is not how attackers proceed. They guess.

An attacker with a stolen list of hashes takes a candidate password, hashes it, and checks whether the result appears anywhere in the list. Then they try the next candidate. Human-chosen passwords are not random. They cluster around dictionary words, names, keyboard patterns, sports teams, years, and the same few substitutions of numbers for letters. Lists of real passwords leaked from earlier breaches give attackers an excellent picture of what people actually choose. Working through such lists, along with systematic variations, finds a large share of passwords in any large database.

Two features of plain hashing make this worse. First, general-purpose hash functions are designed to be fast. That is a virtue for checking file integrity and a disaster here, because a single graphics card can compute an astonishing number of fast hashes per second, and the attacker's cost per guess drops accordingly. Second, a plain hash gives the same output for the same password every time. If ten thousand users chose the same weak password, they all have the same hash, and cracking it once cracks all of them. Worse, an attacker can compute hashes for common passwords in advance, store them in a large lookup structure, and reuse that work against every database that used the same unsalted function. Precomputed tables of this kind, including a space-saving variant called rainbow tables, made unsalted hashes almost worthless against common passwords.

## Step Three: Add Salt

The fix for the second problem is a salt: a random value, generated fresh for each user when they set a password, which is mixed into the input before hashing. The salt is stored in plain sight right next to the hash. It is not a secret and does not need to be.

What the salt does is make every user's hash unique, even when their passwords are identical. Two users who both chose a common word now have entirely different stored values. That breaks precomputation, because a table built in advance would have to cover every possible salt, which is hopeless when salts are long and random. It also breaks the economy of scale within a single breach. The attacker can no longer hash a guess once and compare it against every row; they must hash each guess separately for each user's salt. Cracking a million accounts now costs roughly a million times more than cracking one.

Salting does not make a weak password strong. An attacker who focuses on one particular account can still try common passwords against that account's salt. But it turns a bulk operation into a retail one, which changes the economics substantially.

## Step Four: Make It Slow on Purpose

The fix for the first problem, the raw speed of guessing, is to replace the fast hash with a function that is deliberately expensive to compute. This feels backward until you think about the asymmetry involved. A legitimate login computes the function once. Taking a noticeable fraction of a second for that is invisible to the user. An attacker needs to compute it billions of times. Slowing each computation down by a large factor slows the attacker down by the same factor, while the user barely notices.

The family of functions built for this purpose is usually called password hashing functions or key derivation functions. PBKDF2 achieves slowness by iterating an ordinary hash function many thousands of times, with the iteration count chosen by the system and stored alongside the hash. Bcrypt, designed in the late 1990s and built on the Blowfish cipher, introduced a tunable cost parameter and has aged remarkably well. Both share a useful property: as hardware gets faster, the work factor can be raised, so the function stays expensive.

Attackers responded to slow functions by moving to specialized hardware. Graphics cards and custom chips can run many computations in parallel, and a function that only consumes processor time can be accelerated enormously on such hardware. The next generation of designs answered by making the computation consume large amounts of memory as well. Memory is comparatively expensive to replicate across thousands of parallel units, so a memory-hard function narrows the advantage that specialized hardware enjoys. Scrypt was an early design of this kind. Argon2, which won an open competition for password hashing in the mid-2010s, lets the system tune time cost, memory cost, and parallelism independently, and is the usual first recommendation for new systems today.

The practical upshot is a short rule. Use a dedicated password hashing function, preferably a memory-hard one, use a well-maintained library rather than writing it yourself, and set the cost parameters as high as your login servers can tolerate. Revisit those parameters every few years.

## Step Five: Optional Extras

A few further measures add depth. One is a pepper: a secret value, unlike the salt, that is mixed into every password hash and kept outside the database, in configuration or in a hardware security module. If the database alone is stolen, the attacker cannot even begin guessing without the pepper. The cost is operational: a pepper that is lost makes every stored password unverifiable, and rotating it is awkward.

Another is upgrading old hashes gracefully. A system that stored passwords with an old, fast function cannot recompute them with a better one, because it does not know the passwords. But it can wrap the old hash inside the new function immediately, and then, the next time each user logs in successfully, compute a fresh hash directly from the password they just typed. Over time the population migrates without anyone having to reset anything.

## What Storage Cannot Fix

Even perfect storage protects only against one threat: the offline cracking of a stolen database. It does nothing about passwords that were guessed online through the login form, captured by a phishing page, logged by malware on the user's machine, or reused from another site that stored them badly. Those threats call for other defenses, including rate limiting on login attempts, checking new passwords against lists of known-breached passwords, and second authentication factors.

Password policy has also shifted, partly because of what storage research revealed about how people actually behave. Rules that force a capital letter, a digit, and a symbol tend to produce predictable patterns, and forced periodic changes tend to produce small, guessable increments. Guidance from bodies such as the United States National Institute of Standards and Technology has moved toward favoring length over complexity rules, dropping routine forced expiry, and screening new passwords against known-compromised lists. Password managers, which let people use long random passwords without remembering them, address the reuse problem that no amount of server-side care can touch.

The deeper trend is toward removing shared secrets from the picture entirely. Passkeys and similar schemes built on public-key cryptography leave the server holding only a public key, which is useless to a thief. Where that transition happens, the question of what sits in the second column becomes much less frightening. Until it is complete, though, billions of passwords will continue to sit in databases, and the difference between a breach that ends in an apology and a breach that cascades across the internet will come down to whether someone, at some point, chose a slow, salted function and set its cost high enough.

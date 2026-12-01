# Something You Know, Something You Have, Something You Are

At a bank counter a generation ago, proving who you were might involve a signature on a slip, a passbook with your account details, and the teller's memory of your face. Without anyone calling it that, the bank was checking three different kinds of evidence at once. The signature was a skill you possessed, the passbook was an object you carried, and your face was a feature of your body. A forger might copy one of these, but copying all three was much harder.

Computer security formalized this intuition into a short taxonomy that has proved remarkably durable. Authentication factors, the kinds of evidence a system can use to confirm that you are who you claim to be, fall into three classic categories: something you know, something you have, and something you are. Understanding what each category offers, and how each one fails, explains why multi-factor authentication works, why some versions of it work much better than others, and why the field is now moving toward methods that change the picture again.

## Something You Know

The knowledge factor is the oldest and still the most common: a password, a PIN, a passphrase, the answer to a security question. Its appeal is obvious. It costs nothing to issue, requires no hardware, and can be changed instantly. Anyone can use one anywhere.

Its weaknesses are just as familiar. A secret that lives in a human head has to be memorable, and memorable secrets tend to be guessable. People reuse the same few passwords across many services, so a breach at one site exposes accounts at others. Knowledge can be shared, deliberately or not: told to a colleague, written on a note, typed into a convincing fake login page, or captured by malware recording keystrokes. And once a secret is known to an attacker, nothing about it reveals that it has been stolen. The legitimate owner and the thief present exactly the same evidence.

Security questions deserve a special mention, because they are knowledge factors at their worst. The answers to questions about your first school, your mother's maiden name, or the street you grew up on are frequently discoverable through public records and social media, and people cannot change them after a breach. Guidance from standards bodies has moved away from them for good reason.

## Something You Have

The possession factor is a physical or digital object that the legitimate user holds and an attacker presumably does not. Examples include a bank card with a chip, a small hardware token that displays a changing code, a phone with an authenticator app, and a security key that plugs into a computer or taps against a phone.

The idea behind possession is that stealing an object is a different kind of attack from guessing or phishing a secret. It usually requires physical proximity, and the owner is more likely to notice that the object is missing. A thief in another country who has your password still lacks your phone.

The quality of possession factors varies a great deal, though, and the differences matter. One of the most widespread forms, a code sent by text message, ties possession to a phone number rather than a physical device. Phone numbers can be transferred to a new SIM card through social engineering of mobile carrier staff, a fraud known as SIM swapping, and messages can sometimes be intercepted through weaknesses in the telephone network's signaling systems. SMS codes are still far better than a password alone, but they are the weakest common form of the possession factor.

Authenticator apps generating time-based one-time passwords improve on this. The app and the server share a secret established at setup, and both compute a short code from that secret and the current time, so the code changes every thirty seconds or so. Nothing travels over the phone network, and the secret lives on the device. The remaining weakness is that the code is still something the user reads and types. A sufficiently sophisticated fake login page can ask for it and relay it to the real site immediately, within the short window in which it remains valid.

Push notification approvals, where a login attempt triggers a prompt on your phone asking you to approve or deny it, are convenient but carry their own risk. An attacker with a stolen password can trigger prompt after prompt, hoping that a distracted or irritated person eventually taps approve. Designs that require the user to type a number shown on the login screen into the phone prompt make this harder, because approving blindly is no longer enough.

## Something You Are

The inherence factor is biometric: a fingerprint, a face, the pattern of an iris, a voice. Biometrics feel like the ideal authentication, since you cannot forget your face or leave your fingerprint at home, and they have become ubiquitous on phones and laptops.

They have peculiar properties, though. Biometric matching is probabilistic rather than exact. The sensor never captures your finger the same way twice, so the system decides whether the new reading is close enough to the stored template, and every such system trades false acceptances against false rejections. Biometrics are also not secret in any meaningful sense. You leave fingerprints on every glass you touch, and your face is visible to everyone you pass. The security of a biometric system therefore depends heavily on liveness detection, the ability to tell a real finger or face from a reproduction, and on the integrity of the sensor and the device processing it.

The most serious problem is that biometrics cannot be revoked. If a password database leaks, users change their passwords. If a database of fingerprint templates leaks, nobody can issue new fingers. For that reason, well-designed systems keep biometric templates on the user's own device, often inside dedicated secure hardware, and use the biometric only to unlock a local credential. The server never sees your fingerprint; it sees a cryptographic proof that the device's owner was present. In that arrangement the biometric is effectively a convenient way to unlock a possession factor.

## Why Combining Factors Works

Multi-factor authentication requires evidence from at least two different categories. The logic is that the categories fail in different ways. A password can be phished from across the world but cannot be pickpocketed. A phone can be stolen from a café table but cannot be guessed. An attacker who wants to defeat both has to mount two different kinds of attack, often requiring different skills and positions, against the same person at the same time.

Two passwords do not count as two factors, because both fail the same way: a phishing page can ask for both. The distinction between categories is what gives the combination its strength. Adding even a modest second factor to a password eliminates a very large share of account takeovers, because so much of that activity depends on passwords alone, obtained in bulk from breaches and tried automatically.

Systems also consider weaker contextual signals that do not fit neatly into the three categories: the location and network of a login attempt, the device's history, the time of day, the speed of typing. These risk signals are often used to decide when to ask for a second factor, so that a login from a familiar laptop at home may pass quietly while one from a new device abroad faces extra scrutiny.

## The Phishing-Resistant Turn

The most important recent development in authentication has been the spread of methods designed so that a fooled user still cannot hand an attacker a usable credential. Security keys built on the FIDO standards, and their newer software-backed relatives called passkeys, use public-key cryptography. When you register with a website, your device generates a pair of keys, keeps the private key, and gives the site the public key. To log in, the site sends a challenge, and your device signs it with the private key after you unlock it with a PIN or biometric.

Two features make this approach different in kind. First, the server stores nothing secret; a breach of its database yields only public keys, which are useless to an attacker. Second, the device binds each credential to the website's actual domain. If you are tricked into visiting a look-alike site, your device does not recognize that domain and will not produce a valid signature for it. The protection does not rely on the user noticing anything at all.

Passkeys also blur the old categories in an interesting way. A single gesture, such as touching a fingerprint sensor on a phone, simultaneously demonstrates possession of the device that holds the private key and inherence through the biometric that unlocks it. The three-category model remains a good way to think about evidence, but the best modern systems combine factors inside the device so smoothly that users experience them as one step.

## Recovery: The Forgotten Factor

Every authentication system has a back door that is easy to forget: account recovery. What happens when someone loses their phone, forgets their password, or breaks their security key? If the answer is an email link or a call to a help desk that can be talked into resetting things, then the real strength of the account is the strength of that recovery path, not of the factors on the front door. Attackers know this and frequently target recovery processes directly.

Strong designs treat recovery as part of authentication rather than an afterthought: multiple registered keys or devices, recovery codes stored somewhere safe, and help desk procedures that verify identity carefully even when the caller sounds stressed and plausible. The old bank teller, checking a signature against a card and glancing up at a familiar face, would have recognized the principle at once. Evidence is only as good as the hardest-to-fake piece required, and the person asking for an exception is exactly the one to check most carefully.

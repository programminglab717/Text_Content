# How to Recognize a Phishing Message

The email arrives at four in the afternoon on a Friday. It carries the logo of a delivery company you have used, says that a parcel addressed to you could not be delivered because of an unpaid customs fee of a couple of dollars, and offers a button to pay it and reschedule. You did order something this week. The amount is trivial. The button is right there. And that is precisely the shape of a phishing message: an ordinary-looking request, arriving at a plausible moment, asking for one small action that seems too minor to think hard about.

Phishing is the practice of impersonating a trusted party to trick someone into handing over credentials, money, or access, or into running something harmful. It is the most common way that intrusions begin, not because it is technically sophisticated but because it targets the one component of every system that cannot be patched: a busy person making a quick decision. This guide is about recognizing it, from the point of view of the person receiving the message and the organization trying to protect them.

## What Phishing Is After

It helps to start with the attacker's goals, because a message makes more sense once you know what it wants from you. Nearly every phishing attempt is trying to get one of a few things.

The most common target is credentials. The message leads to a page that imitates a familiar login screen, for email, a bank, a cloud storage service, or a company's single sign-on portal. Whatever you type goes to the attacker. With a working email password in hand, they can read your mail, reset passwords on other services, and send further phishing messages from your genuine account to people who trust you.

The second target is money, directly. Invoice fraud and business email compromise work this way: a message appears to come from a supplier announcing new bank details, or from an executive asking for an urgent transfer or a batch of gift cards. No link or attachment may be involved at all. The entire attack is the request itself.

The third target is execution. The message carries an attachment or a link that downloads something, and the point is to get malicious software running on your machine. Documents that ask you to enable editing or content, compressed archives with unexpected contents, and files posing as invoices or shipping notices are typical carriers.

The fourth target is information about you or your organization, gathered for a later, more precise attack. A seemingly harmless survey or a reply asking you to confirm who handles payments can be reconnaissance.

## The Signals in the Message Itself

No single sign proves that a message is phishing, and polished attacks can avoid most of them. But certain features recur, and learning to notice them builds a useful habit of pausing.

Urgency and pressure come first. Phishing messages almost always try to shorten the time you spend thinking. Your account will be suspended within twenty-four hours. Your payment failed. Unusual sign-in activity was detected. The CEO needs this done before a meeting ends. The pressure is not an accident; a person who slows down is a person more likely to notice what is wrong. Legitimate organizations do sometimes send urgent messages, but urgency combined with a request for credentials or payment is a strong reason to stop.

The second signal is a mismatch between who the message claims to be from and where it actually comes from. The display name might say a bank or a colleague, while the underlying address belongs to an unrelated domain or a free webmail account. Attackers also register domains that differ from the real one by a single character, swap letters that look alike, or add plausible words, so that a quick glance reads the address as genuine. On a phone, where the full sender address is often hidden by default, this signal is harder to check and correspondingly easier to miss.

The third is the link itself. Hovering over a link on a computer, or long-pressing it on a phone, usually reveals where it really goes, and that destination can differ entirely from the text displayed. The part of a web address that matters most is the registered domain just before the first single slash, read from right to left: in an address beginning with the name of a well-known bank followed by a dot and then an unrelated domain, the bank's name is merely a subdomain of somebody else's site. Link shorteners and redirect services can hide the true destination, which is itself a reason for caution when the message is asking you to log in.

The fourth is a request that breaks the normal process. Your bank does not ask you to confirm your full password by email. Your IT department does not need you to read out a code that just arrived on your phone. A supplier changing bank details should be a rare event handled through an established procedure, not a casual note. When a message asks you to do something outside the usual channel, the unusualness is the clue.

The fifth signal, which used to be the most reliable, is poor writing: awkward grammar, odd spelling, generic greetings. It is becoming less useful. Many phishing campaigns are now fluent, well formatted, and personalized with details scraped from public profiles or earlier breaches. Treat bad writing as a warning when you see it, but do not treat good writing as reassurance.

## Targeted and Unusual Forms

Mass phishing casts a wide net with generic lures. Spear phishing aims at specific people, using information about their role, their colleagues, and their current projects to make the message believable. A message to an accounts payable clerk referencing a real supplier and a real open invoice is far more convincing than a generic lottery win. When the targets are senior executives, the practice is sometimes called whaling.

Phishing is not confined to email. Text messages carry the same lures, often about deliveries, tolls, or bank alerts, and the small screen makes inspection harder. Voice calls, sometimes called vishing, can be remarkably effective, especially when a caller claims to be from the IT help desk and needs your cooperation to fix a problem. Messages on collaboration platforms and social networks, QR codes printed on posters or sent in documents, and fake search engine advertisements that lead to imitation download pages all fall within the same family.

Some modern attacks are designed to defeat the second factor of authentication as well. A fake login page can relay everything you type, including the one-time code from your phone, to the real site in real time, giving the attacker a live session. Other attacks bombard a target with push notification approval requests, hoping that a tired person will eventually tap accept to make them stop. Recognizing that you did not initiate a login is the key defense against this pattern: an approval request you did not expect should always be refused and reported.

## What to Do When Unsure

The most valuable habit is verification through a separate channel. If a message claims to be from your bank, do not use its link; open the bank's app or type its address yourself. If a colleague asks for an unusual payment, call them on a number you already know, not one included in the message. If IT asks for something strange, contact the help desk through its normal channels. Attackers control the message; they rarely control your independent path to the real organization.

Reporting matters as much as avoiding. Most organizations have a simple way to flag suspicious messages, and a report from one person can let security staff find and remove the same message from many other inboxes before anyone else clicks. If you did click, entered a password, or opened an attachment, report that too, quickly. The early minutes after a compromise are when containment is cheapest, and organizations that punish people for admitting mistakes tend to learn about those mistakes only much later, when the damage is greater.

## What Organizations Can Do

Relying entirely on people to spot every phishing message is a losing strategy, because the attacker only needs one success. Good defenses reduce the number of messages that reach people and the damage any single click can do.

Email authentication standards such as SPF, DKIM, and DMARC let receiving servers check whether a message claiming to come from a domain was really sent by that domain's authorized systems, which makes exact impersonation of an organization's own address much harder. Filtering services catch large volumes of known-bad messages and links. Marking messages from outside the organization with a visible banner helps people notice when a supposed colleague is writing from elsewhere.

The strongest technical defense against credential phishing is authentication that cannot be phished. Hardware security keys and passkeys based on the FIDO standards bind each login to the real website's domain, so a credential created for a genuine site simply will not work on a look-alike page, no matter how convincing it is. Where those are deployed, a person who is completely fooled by a fake login page still cannot hand over a usable login.

Training helps when it is respectful and practical. Short, regular exercises that teach people what to look for and make reporting easy tend to build better habits than annual lectures or simulated phishing campaigns designed mainly to catch people out. The goal is not a workforce that never clicks anything, which is impossible, but one that pauses at the right moments and speaks up quickly when something feels wrong.

Back to the parcel and its tiny customs fee. The sensible response is not to analyze the logo or squint at the grammar. It is to close the message, open the delivery company's site or app directly, and look up the tracking number there. If the fee is real, it will be waiting. If it is not, you have spent thirty seconds and lost nothing.

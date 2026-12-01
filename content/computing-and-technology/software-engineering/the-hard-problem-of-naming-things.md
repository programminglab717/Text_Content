# The Hard Problem of Naming Things

A developer creates a new class and pauses with the cursor blinking where its name should go. The class takes incoming shipment records, checks them against purchase orders, flags discrepancies, and sends a summary to the warehouse team. `ShipmentProcessor` feels too vague. `ShipmentValidator` misses the part about notifying the warehouse. `ShipmentReconciliationAndNotificationService` is accurate but absurd. After a minute of this, the developer types `ShipmentManager` and moves on, faintly dissatisfied, knowing that "manager" means almost nothing and that someone, possibly themselves, will be confused by it later.

Programmers joke about this constantly. A quip usually attributed to the engineer Phil Karlton lists naming as one of the only two genuinely hard problems in computer science, the other being cache invalidation. The joke works because it seems absurd that choosing a word should rank alongside a deep technical problem, and because everyone who has written code for long enough suspects that it really does.

## Why a Name Carries So Much

Code is read far more often than it is written. A function written in an afternoon may be read hundreds of times over the following years, by its author and by people who never met the author. Each reading begins, before anything else, with the names: of the function, its parameters, the variables inside it, the other functions it calls. These names are the reader's first and often only guide to what the code means. A reader who encounters `reconcileShipments(orders, received)` has a reasonable idea of what is about to happen before reading a single line of the body. A reader who encounters `handle(a, b)` has to read the entire body, and possibly the bodies of the functions it calls, to find out.

A name is a compression of intent. It packs a description of what something is or does into a word or a few words, so that readers can reason at the level of concepts rather than mechanics. When the compression is good, a program reads almost like a description of its own purpose. When it is bad, every reader has to decompress the code manually, again and again, paying the cost each time.

Worse than an empty name is a dishonest one. A variable called `activeUsers` that actually includes users who have been inactive for months, because the definition changed and the name did not, will mislead every reader who trusts it. Misleading names are more harmful than meaningless ones, because a meaningless name at least announces that the reader needs to look closer, while a misleading name encourages them not to.

## The Difficulty Is Usually Not About Words

The struggle over `ShipmentManager` is instructive, because the difficulty is not really a matter of vocabulary. The developer could not find a good name because the class does several things that do not belong together: validation, reconciliation, and notification. Any accurate name has to list all three, and a name that lists three responsibilities is a sign that the class has three responsibilities.

This is one of the most useful observations in software design, and it turns naming from a cosmetic exercise into a diagnostic one. When something is hard to name, it is often because it is not a single coherent thing. The cure is not a better word but a better structure. Split the class into a reconciler that compares shipments to orders and a notifier that sends summaries, and each piece suddenly has an obvious name. The words were never the problem; the design was.

The reverse is also true. A name that comes easily often signals a clean concept. If a function can be called `parseDate` and nothing more, it probably does one thing well. Designers sometimes use this deliberately, trying to name a component before building it. If no clear name presents itself, they reconsider the boundaries before writing any code.

Vague words like "manager," "helper," "handler," "util," "data," and "info" tend to appear precisely where this diagnostic has been skipped. They are not always wrong, but they are frequently placeholders for a concept that has not been thought through. A module called `utils` is, almost by definition, a place where unrelated things accumulate because nobody could decide where else they belonged.

## Length, Scope, and Context

How long should a name be? There is no single answer, but there is a useful rule of thumb: the length of a name should grow with the distance over which it must be understood. A loop counter that lives for three lines can be called `i`, and everyone will understand it, because its entire life is visible at a glance. A variable that lives for an entire function needs a more descriptive name. A function exported from a module and called from dozens of places across a large codebase needs a name that will make sense to someone reading it far from where it was defined, with none of the surrounding context.

Context also lets names be shorter. Inside a class called `Invoice`, a method called `total` is perfectly clear; there is no need to call it `invoiceTotal`. A function in a module called `geometry` can be called `distance` rather than `geometricDistance`. Repetition between a name and its context is noise that every reader has to skim past.

Some conventions try to pack additional information into names. Hungarian notation, developed at Microsoft and associated with the programmer Charles Simonyi, prefixed variable names with abbreviations indicating something about their kind. In its original form, the prefixes were meant to encode the semantic kind of a value, for example distinguishing a row index from a column index, which could prevent real bugs. In widespread practice the prefixes came to encode the underlying data type instead, information that the compiler already knew, and the convention fell out of favor in many communities as type systems and editors improved. The episode shows how a naming convention can lose its purpose as it spreads.

Smaller conventions do more quiet work than they get credit for. A boolean named `isExpired` or `hasPermission` reads naturally inside a condition and announces its type to anyone who sees it, while a boolean named `status` or `flag` forces the reader to look up what true and false mean. A function that returns a value reads best as a noun or a question; a function that changes something reads best as a verb. Programming communities also develop their own spelling habits, with some favoring words joined by underscores and others favoring capitalized humps, and following the local habit matters more than which habit it is. The deeper principle is consistency. If one part of a codebase says `fetch`, another says `load`, and a third says `retrieve` for the same kind of operation, readers will reasonably suspect that the three words mean three different things, and will waste time discovering that they do not.

## Speaking the Language of the Domain

Much software models some part of the real world: banking, logistics, medicine, insurance. Each of these domains has its own vocabulary, often precise and hard-won. In insurance, a policy, a claim, and a coverage are distinct things. In shipping, a consignment, a shipment, and a parcel may mean different things to different people, and getting them confused can be expensive.

Eric Evans, in his influential book on domain-driven design, argued that the code should use the same words as the experts who understand the domain, and that developers and domain experts should work toward a shared vocabulary, which he called a ubiquitous language, used consistently in conversation, documentation, and code. When the code calls something a "booking" but the business calls it a "reservation," every conversation between developers and users requires translation, and translation introduces errors.

This is harder than it sounds, because domain vocabulary is often messier than it looks. Different departments may use the same word for different things, or different words for the same thing. Untangling this can expose genuine confusion about how the business works. Some of the most valuable design discussions in a project begin with someone asking what, exactly, a particular word means.

## Names Drift

Names that were accurate when chosen can become inaccurate over time. A function called `sendEmail` gets extended to also send text messages. A table called `customers` starts holding records for suppliers too. Nobody renames anything, because renaming feels like busywork and might break something, and gradually the names stop describing what the code does.

Within a single codebase, modern tools make renaming relatively safe. An editor that understands the language can rename a function and update every reference to it in seconds. The real costs lie elsewhere: in names that leak into database schemas, configuration files, public interfaces, or the shared vocabulary of the team. These are expensive to change, and their cost tends to be paid in confusion rather than in any single moment of breakage.

There is no permanent solution. Good teams treat names as something to maintain, like tests or documentation, rather than as decisions made once and then frozen. When a name stops fitting, they notice it and change it while the change is cheap. When someone asks "what does this actually do?" about a function whose name should have answered the question, they take it as a sign that the name, or the function, needs attention.

The developer with the blinking cursor eventually returned to `ShipmentManager`. Splitting it into `ShipmentReconciler` and `DiscrepancyNotifier` took less than an hour. The tests got simpler, the next feature landed cleanly in one of the two halves, and the word "manager" never came back.

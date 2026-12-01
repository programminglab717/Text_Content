# Privacy Engineering and the Data You Never Collect

In 2006 an internet company released a large file of search queries to researchers, intending to support academic work on how people search. Names had been removed; each user was represented only by a number. Within days, journalists took one of those numbers, read through the searches attached to it, and found an older woman living in a small town in Georgia. Her queries about local businesses, her neighbors' surnames, and her own medical worries had described her more precisely than any name would have. The company apologized and took the file down, but copies were already circulating.

The episode is a small parable for privacy engineering, the discipline concerned with building systems that handle personal information without betraying the people it describes. The lesson it teaches is uncomfortable: removing obvious identifiers is not the same as protecting people, and data that has been released or retained cannot be called back. The most reliable privacy protection is often not a clever technique applied after the fact, but a decision made early in design about what to collect at all.

## Privacy Is Not Just Security

Privacy and security overlap, and they are often managed by the same people, but they are not the same thing. Security asks whether data is protected against unauthorized access. Privacy asks whether the authorized uses are appropriate in the first place. A system can be perfectly secure, with every record encrypted and every access logged, and still violate its users' privacy by collecting far more than it needs, keeping it forever, combining it in ways nobody expected, or sharing it with partners for purposes the users never imagined.

That distinction gives privacy engineering its particular character. Much of the work is not about adversaries breaking in. It is about the organization's own behavior: which fields a form asks for, how long logs are retained, which teams can query which tables, what gets sent to analytics services, and whether a feature built for one purpose quietly gets repurposed for another. The adversary, in many privacy failures, is the slow accumulation of reasonable-sounding decisions.

Ann Cavoukian, a former Information and Privacy Commissioner of Ontario, popularized the phrase privacy by design to capture the idea that privacy should be a default property of systems rather than a setting users have to find or a review conducted at the end. The phrase has since been absorbed into regulation in several jurisdictions, but the engineering meaning is simpler than the legal one. It means asking privacy questions at the same time as asking performance and reliability questions, when the answers are still cheap to change.

## The Strongest Technique Is Not Collecting

Data minimization is the least glamorous privacy technique and the most powerful. Information that a system never collects cannot leak in a breach, cannot be subpoenaed, cannot be misused by an insider, and cannot be repurposed by a future product team. Every field in a database is a liability as well as an asset.

In practice, minimization means interrogating each piece of data. Does a delivery service need a customer's date of birth? Does an analytics pipeline need precise location, or would a city suffice? Does a support system need to store full payment card numbers, or would the last four digits do? Often the answer turns out to be that the data was collected because a form template included it, because a developer thought it might be useful someday, or because nobody asked. Removing such fields is unglamorous work, but each removal permanently eliminates a category of risk.

Retention is minimization over time. Data that was legitimately needed last month may not be needed next year, and systems should delete it on a schedule rather than keeping everything by default. Deletion sounds trivial and is often surprisingly difficult in practice, because copies spread into backups, caches, analytics warehouses, logs, and partner systems. A privacy-conscious architecture tracks where personal data flows so that deletion can actually reach all of it.

## The Trouble With Anonymization

When organizations want to use or share data while protecting individuals, the instinctive move is to anonymize it by stripping out names, addresses, and account numbers. The search log episode was one of several cases that showed how weak this is.

In a well-known earlier demonstration, the computer scientist Latanya Sweeney showed that a combination of just three attributes, ZIP code, date of birth, and sex, was enough to single out a large majority of Americans. Using a supposedly anonymized release of state employees' hospital records along with a purchased voter roll, she identified the medical records of the governor of Massachusetts. A few years later, two researchers showed that a movie rating dataset released for a public competition, with user names removed, could be linked to identifiable public reviews on another site by comparing patterns of ratings and dates. People's preferences, it turned out, were nearly as distinctive as fingerprints.

The underlying problem is that identity is not stored in one column. It emerges from combinations of attributes, and the more detailed a record is, the more likely its combination is unique. Pseudonymization, replacing names with consistent random identifiers, protects against casual identification but leaves the full pattern of each person's behavior intact, and patterns can be matched against other data.

Researchers proposed formal responses. K-anonymity, associated with Sweeney, requires that every record in a released dataset be indistinguishable from at least k minus one others on the attributes an attacker might know, typically by generalizing values such as replacing exact ages with ranges. It helps, but it can still leak information when everyone in a group shares the same sensitive attribute, and it degrades badly for high-dimensional data.

## Differential Privacy

The most rigorous answer to date is differential privacy, formalized in the mid-2000s by Cynthia Dwork and colleagues. Rather than trying to make individual records unidentifiable, differential privacy constrains what can be learned from the outputs of an analysis. The guarantee, roughly, is that the result of a query should be almost the same whether or not any particular individual's data was included. If your presence or absence barely changes the answer, the answer cannot reveal much about you.

The usual mechanism is carefully calibrated random noise. A count of how many people in a region have a certain condition is reported with a small random amount added or subtracted, chosen so that the aggregate is still useful while any one person's contribution is masked. A parameter, usually called epsilon, sets the trade-off between accuracy and privacy, and a crucial feature of the framework is that privacy loss adds up across queries. An organization answering many questions about the same data must track a privacy budget, because enough precise answers can eventually be combined to reconstruct the underlying records.

Differential privacy has moved from theory into large deployments. Several technology companies use variants of it to collect usage statistics from devices without learning about individual users, and the United States Census Bureau adopted it to protect the published results of the 2020 census, a decision that generated real debate about the accuracy cost for small geographic areas. That debate is itself instructive. Privacy protection is not free, and the honest version of the discipline makes the trade-off explicit rather than pretending it does not exist.

## Privacy in the Machinery

Beyond these headline techniques, much privacy engineering happens in ordinary infrastructure. Access controls ensure that a support agent can see the customer they are helping but not browse arbitrary accounts, and audit logs make inappropriate browsing visible. Encryption protects data at rest and in transit, and more advanced designs encrypt data so that even the service operator cannot read it, as in end-to-end encrypted messaging. Tokenization replaces sensitive values with placeholders in most of the system, keeping the real values in a single tightly controlled vault.

Data inventories and flow maps answer the question of where personal information actually lives, which most organizations cannot answer accurately without deliberate effort. Privacy reviews, conducted when new features are designed, ask the same questions threat models ask about security, but focused on appropriate use: what data does this feature need, who will see it, how long will it be kept, and would the people it describes be surprised by what happens to it?

That last question, whether people would be surprised, is perhaps the most useful single test. The philosopher Helen Nissenbaum developed a framework called contextual integrity, which holds that privacy is violated when information flows in ways that break the norms of the context in which it was shared. A medical history shared with a doctor carries expectations about where it may go. The same information flowing to an employer or advertiser breaks those expectations, even if no law is violated and no system is hacked.

## Designing for Forgetting

The woman in Georgia did nothing wrong. She typed questions into a search box, as everyone does, under an implicit expectation about who would see them. The system she used was not breached in any technical sense. It simply retained her searches, assigned them a stable number, and later released them on the assumption that the number was enough to protect her.

A privacy-engineered version of that system might have kept search logs for a short window and then aggregated them. It might have broken the link between queries from the same user after some period. It might have released statistics protected by noise rather than raw records. Each of those decisions would have cost something in research value or convenience. Each would also have meant that a reporter with a file and an afternoon could not have found her. Privacy engineering is, in large part, the practice of making those trade-offs deliberately and early, while forgetting is still an option.

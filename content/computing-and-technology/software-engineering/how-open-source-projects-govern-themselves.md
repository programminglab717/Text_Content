# How Open Source Projects Govern Themselves

A pull request arrives at a popular open source library from a stranger. It adds a feature that a handful of users have been requesting for a year. The code is clean, the tests pass, and the change is small. But one long-time contributor thinks the feature belongs in a separate plugin, another worries about the maintenance burden, and a third thinks the whole approach conflicts with a redesign that was discussed, inconclusively, in a thread eighteen months ago. Who decides?

In a company, the answer would follow an org chart. In an open source project, there is often no org chart at all, or only an informal one that nobody has written down. The people involved may live on different continents, work for competing employers, or contribute purely in their spare time. None of them can be fired or ordered around. Yet the most successful projects make thousands of such decisions, keep a coherent direction for decades, and survive the departure of their founders. They manage this through governance: the rules, formal or unwritten, about who has authority to decide what, and how disagreements are resolved.

## The Benevolent Dictator

The simplest model, and historically one of the most common, puts a single person in charge. This person is usually the project's founder, and the half-joking title that the community adopted for the role is benevolent dictator for life. The dictator listens to discussion, delegates freely, and generally lets the community work things out, but when consensus fails, they make the final call.

Python is the best-known example. Guido van Rossum created the language and held that role for nearly three decades, settling contentious design questions through the project's enhancement proposal process. In 2018, after an especially bruising debate over a new piece of syntax, he stepped down, saying in effect that he no longer wanted to fight so hard for decisions and then be personally attacked for them. The Python core developers then had to design a replacement, and after considering several alternatives they chose an elected steering council of five people, which now holds the authority he once exercised alone.

Linux has a similar structure at its peak, with Linus Torvalds holding final say over what goes into the mainline kernel. But the kernel is far too large for one person to review in detail, so authority is layered. Maintainers own particular subsystems, such as a family of device drivers, a filesystem, or the networking stack, and they collect, review, and forward changes up a chain of trust that ends with Torvalds. He trusts his lieutenants, they trust theirs, and a patch from a newcomer usually reaches the top only after passing through several layers of people who have vouched for it.

The dictator model is efficient and can produce a remarkably coherent design, because a single sensibility shapes the whole. Its weaknesses are concentration and succession. Everything depends on the dictator's judgment, availability, and temperament, and when that person tires or leaves, the project faces a crisis that it has often done little to prepare for.

## Meritocracy and the Apache Way

The Apache Software Foundation, which hosts hundreds of projects ranging from web servers to data processing frameworks, developed a different approach. Authority in an Apache project is earned through contribution. A newcomer submits patches. If they contribute well over time, the existing committers may invite them to become a committer themselves, with the right to modify the codebase directly. The most engaged committers form a project management committee, which is responsible for the project's direction and releases and reports to the foundation's board.

Decisions in this model are made largely through a consensus process built on lightweight voting. Members express support, neutrality, or opposition with simple marks, and many routine decisions proceed under what is called lazy consensus: someone announces an intention, and if nobody objects within a reasonable time, it goes ahead. For certain important matters, such as approving a release, a defined number of binding votes is required. A strong objection from a committer, especially one accompanied by a technical justification, carries real weight and usually forces further discussion.

The foundation is also deliberate about independence. Projects are expected to have contributors from more than one organization, so that no single company can control the direction. New projects enter through an incubator, where they learn the foundation's practices and demonstrate that they can build a healthy, diverse community before graduating to full status.

## Constitutions and Elections

Some communities have gone further and written explicit constitutions. Debian, the long-running Linux distribution built entirely by volunteers, is the classic example. It has a formal constitution that defines the powers of an elected project leader, a technical committee that resolves disputes when developers cannot agree, and a process by which the developers as a whole can override almost any decision through a general resolution. Debian also has a social contract, a public statement of its commitments to users and to free software, that functions as a kind of founding charter.

This degree of formality can seem heavy for a software project, and Debian's debates are famously long. But formality has virtues for a project that large and that old. Everyone knows how decisions are supposed to be made, and when a dispute escalates, there is a defined path for resolving it rather than an exhausting stalemate.

Newer projects often land somewhere in between. Rust, for instance, has long relied on a public request-for-comments process in which significant changes are proposed in writing, debated openly, and accepted or rejected by the team responsible for that area. Its top-level governance has been reworked more than once as the project grew, which is itself typical: structures that suit a small group of enthusiasts tend to strain once a project has thousands of contributors and corporate users depending on it.

## Foundations, Companies, and Money

Behind many open source projects sits a legal entity, often a nonprofit foundation. Foundations hold things that individuals and loose communities cannot easily hold: trademarks, domain names, donated funds, contracts for infrastructure. The Python Software Foundation, the Linux Foundation, and many smaller ones serve this role. A foundation can also provide neutral ground for companies that compete commercially but want to collaborate on shared infrastructure, since no single company owns the project.

Other projects are effectively controlled by a single company that employs most of the maintainers. This can work well, since a company can fund sustained full-time development that volunteers cannot. But it creates a different kind of governance risk. The company's interests may diverge from the community's, and when that happens, the company holds most of the cards. Several companies in recent years have changed the licenses of projects they controlled, moving away from open source terms to restrict how competitors could use the code. Communities have sometimes responded by forking the last openly licensed version and continuing under neutral stewardship.

## The Right to Fork

That response points to the deepest feature of open source governance: everyone holds an exit option. Because the code is openly licensed, anyone can copy it and start a new project if they disagree strongly enough with the direction of the original. This right to fork shapes governance even when it is never exercised. Maintainers know that if they ignore their community for too long, the community can leave and take the code with it.

Forks have reshaped several major projects. When development of the OpenOffice suite stalled under corporate ownership, many of its contributors left to create LibreOffice, which became the more active project. In the Node.js world, a group of core contributors frustrated with governance created a fork called io.js, and the two later reunited under a new foundation with a more open structure. In both cases the threat of a split, or the split itself, forced the governance changes the contributors wanted.

Forking is costly, though. It divides contributors, confuses users, and duplicates effort, so most communities treat it as a last resort. Its real power lies in the background, as a check on authority that keeps even benevolent dictators attentive to the people who do the work.

## Who Actually Does the Work

Formal structures aside, open source governance has a quieter reality. A great deal of widely used software is maintained by very few people, sometimes by one person in their spare time. Their authority is nominally complete, but in practice they are often overwhelmed by issues, requests, and expectations from users who contribute nothing back. Burnout is a constant risk, and when a lone maintainer walks away, a project depended on by thousands of others can go unmaintained overnight.

Governance in these cases is less about deciding between competing visions than about whether anyone is available to decide at all. Some of the most important recent work in open source has not been about voting rules or constitutions, but about funding maintainers, recruiting co-maintainers, and building the kind of welcoming community that turns a stranger's first pull request into a second, and a tenth, and eventually into someone who can share the load.

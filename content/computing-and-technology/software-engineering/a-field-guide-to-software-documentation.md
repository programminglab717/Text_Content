# A Field Guide to Software Documentation

A new engineer joins a team and is pointed at the wiki. The wiki has a page titled "Getting Started," last edited by someone who no longer works there. It references a setup script that has been renamed, a configuration file that has moved, and a staging server that was decommissioned. Halfway down, the page abruptly switches from installation steps to a long discussion of why the team chose one message queue over another, then ends with a list of command-line flags, about a third of which no longer exist. The new engineer spends two days getting a development environment working, mostly by asking people questions in chat.

This is a common experience, and the usual diagnosis is that the team did not write enough documentation. More often, the problem is that the team wrote the wrong kinds of documentation in the wrong places, mixed together so thoroughly that none of it serves its purpose. Documentation is not one thing. It is a family of related but distinct genres, each answering a different question for a reader in a different state of mind, and much of the craft lies in recognizing which genre a piece of writing belongs to and keeping it there.

## Four Questions a Reader Brings

One widely used way of sorting documentation, associated with the technical writer Daniele Procida and often called the Diátaxis framework, divides it into four kinds according to what the reader needs at that moment. The scheme is not the only way to think about the problem, but it captures something that experienced writers tend to discover on their own.

A reader might be trying to learn: they are new, they do not yet know what questions to ask, and they need to be walked through something from start to finish so that they come out the other side with a working mental model. A reader might be trying to accomplish a specific task: they already understand the basics and need to know how to rotate a credential or add a new field to a form. A reader might be looking something up: they know what they want to do and need the exact name of a parameter, the format of a response, the meaning of an error code. Or a reader might be trying to understand: they want to know why the system is built this way, what alternatives were considered, how the pieces relate.

These four needs correspond to four genres, usually called tutorials, how-to guides, reference, and explanation. The broken wiki page above tried to be all four at once, which is why it failed at each of them.

## Tutorials

A tutorial is a lesson. Its job is to take someone who knows nothing and give them a small, complete, successful experience with the system. It is defined less by what it covers than by what it promises: if you follow these steps exactly, this will work, and you will have learned something by doing it.

Good tutorials are ruthlessly narrow. They do not offer choices, because a beginner has no basis for making them. They do not explain every option or digress into how things work under the hood, because each digression is an opportunity for the reader to lose the thread. They lead the reader down a single well-lit path to a concrete result: a running application, a deployed page, a query that returns data. The understanding comes from having done it, not from having read about it.

The hardest thing about tutorials is keeping them working. Because they promise success, a tutorial that fails on step four is worse than no tutorial at all; it teaches the newcomer that the documentation cannot be trusted. The best teams treat their tutorials almost like tests, running through them regularly, sometimes automatically, and fixing them the moment something drifts.

## How-To Guides

A how-to guide is a recipe for a competent cook. It assumes the reader already knows their way around and has a specific goal in mind. Where a tutorial is organized around learning, a how-to guide is organized around a task, and its title usually says exactly what that task is.

The discipline of a how-to guide is staying on task. It should give the steps required to get the job done and very little else. It can acknowledge that real situations vary and point out where the reader might need to make a decision, which a tutorial would avoid. But it should not stop to teach fundamentals, because the reader already has them, and it should not wander into explaining design rationale, because the reader is in the middle of doing something and wants to get back to it.

Teams often have far more how-to knowledge than they realize, scattered through chat logs, incident notes, and the memories of senior engineers. One of the most valuable documentation exercises is simply to notice when someone asks "how do I…" for the third time and to write the answer down in a place the fourth person will find it.

## Reference

Reference documentation is the dictionary. It describes the machinery: every function, every endpoint, every configuration key, every error code, in a consistent format that a reader can scan quickly. Nobody reads reference documentation from start to finish. They arrive with a specific lookup in mind and leave as soon as they have found it.

The virtues of reference are accuracy, completeness, and consistency. Each entry should follow the same structure, so that the reader learns where to look for the type of a parameter or the list of possible errors. It should describe, not instruct or persuade. And it must match the actual system, which is why so much reference material is generated directly from source code: docstrings, type annotations, and interface definitions turned into browsable pages. Generation does not guarantee quality, since a tool can only publish what someone wrote, but it does keep the structure honest and makes it harder for the documentation to describe a function that no longer exists.

A common failure is reference that is complete in form and empty in substance: every parameter listed, each with a description that simply restates its name. A field called "timeout" described as "the timeout" tells the reader nothing they did not know. The useful information is in the units, the default, the range of sensible values, and what happens when the limit is reached.

## Explanation

Explanation is the genre most often missing. It answers the question "why?" It describes the architecture, the history, the tradeoffs, the alternatives that were considered and rejected. It is the kind of writing a reader might take away and read with a cup of coffee, not while a deployment is half-finished.

Explanation matters because systems carry decisions that are invisible in the code. The code shows that the service writes to a queue rather than calling another service directly; it does not show that the team tried the direct call first and watched cascading failures take down half the platform. Without that context, a future engineer may look at the queue, judge it unnecessary complexity, and remove it. Explanation preserves the reasoning so that later changes can be made with full knowledge of what they might undo.

One lightweight form of explanation that many teams have adopted is the architecture decision record: a short document, written at the time a significant choice is made, describing the context, the decision, and its expected consequences. These records are kept alongside the code and never edited after the fact, except to note that a decision has been superseded. Over time they form a kind of logbook that lets newcomers trace why the system looks the way it does.

## Keeping It Alive

All documentation decays. The code changes and the words do not, and the gap between them widens quietly until someone follows an instruction that no longer works. There is no complete cure for this, but there are practices that slow it down.

Keeping documentation close to the code helps, because it means the person changing the code is more likely to notice the words that describe it. Treating documentation changes as part of the definition of done helps, because it makes updating the docs a normal step rather than an optional extra. Assigning ownership helps, because a page that belongs to everyone tends to belong to no one. Deleting stale documentation helps more than people expect; a missing page sends readers to ask a human, while a wrong page sends them confidently in the wrong direction.

And sorting by genre helps most of all. When a tutorial stays a tutorial and reference stays reference, each piece is smaller, more focused, and easier to keep accurate. The person who changes a configuration flag knows to update the reference entry and the one how-to guide that uses it, without wading through a sprawling page that mixes installation instructions with design philosophy. Good documentation is rarely the result of heroic writing efforts. It is mostly the result of putting each kind of knowledge in the place a reader with a particular need would look for it.

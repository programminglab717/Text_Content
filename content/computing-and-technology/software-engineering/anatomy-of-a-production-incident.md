# Anatomy of a Production Incident

At a little past two in the morning, a phone on a nightstand starts buzzing. The alert on its screen is terse: error rate on the checkout service above threshold. The engineer who picks it up is on call this week, which means that for seven days, whatever breaks is theirs to notice first. They sit up, open a laptop, and look at a graph. The line that is normally flat near zero has climbed into a steep ramp over the past ten minutes. Something is wrong, customers are probably seeing it, and nobody yet knows why.

What happens over the next few hours follows a pattern that most mature engineering organizations have converged on, partly through deliberate design and partly through painful experience. The pattern is less about clever debugging than about coordination: how a group of people, some of them half-awake, can work on a fast-moving problem without tripping over each other or losing track of what they have learned. What follows is a walkthrough of a hypothetical but typical incident, stage by stage.

## Detection and Declaration

The first decision is whether this is an incident at all. Alerts fire for many reasons, including false ones: a monitoring system that lost contact with a server, a brief spike that resolves itself, a threshold set too tightly. The on-call engineer spends a minute or two confirming that the problem is real. They check whether the error rate is still climbing, whether other signals agree, whether customers or support staff are reporting trouble.

Once they are reasonably sure, they declare an incident. This is a small act with large consequences. It usually means opening a dedicated channel or call, assigning a severity level that signals how serious the problem is, and notifying the people who need to know. Many teams have learned to declare early and generously. An incident declared unnecessarily can be closed in five minutes with no harm done. An incident that festers undeclared, while one engineer quietly tries to fix it alone, tends to grow worse while the people who could help remain unaware.

Severity levels vary between organizations but share a logic. The highest level is reserved for something like a complete outage of a core product or a security breach in progress, and it pulls in senior people and leadership regardless of the hour. Lower levels cover degraded performance or failures in less critical systems, and may wait for business hours. The point of the scale is to make the response proportional without anyone having to argue about it in the moment.

The quality of this first stage depends heavily on work done long before the phone buzzed. An alert that fires on something customers actually feel, such as failed checkouts or slow page loads, is far more useful than one that fires whenever a server's processor runs hot, which may or may not matter. Teams that alert on every internal metric tend to drown their on-call engineers in noise, and engineers who are paged constantly for things that turn out to be harmless learn, quite rationally, to respond slowly. Alert fatigue is one of the quieter causes of long outages: the signal was there, but it arrived looking exactly like the dozen false alarms that preceded it.

## Roles

As soon as more than one or two people are involved, the response needs structure. The model many software teams use is borrowed, sometimes explicitly, from emergency services. The Incident Command System, developed for coordinating firefighting agencies during large wildfires, established the idea that every emergency has a single person in charge of coordination, distinct from the people doing the hands-on work.

In a software incident, that person is usually called the incident commander. Their job is not to fix the problem. In fact, the most common advice given to new incident commanders is to keep their hands off the keyboard. The commander tracks what is known, decides what to try next, assigns tasks, makes sure that two people are not unknowingly making conflicting changes to the same system, and decides when the incident is over. They are the one person whose attention stays on the whole picture rather than on whichever graph or log file looks most interesting.

Alongside the commander, there is often a communications lead, who handles updates to people outside the response: support teams fielding customer complaints, executives asking for status, and in some cases a public status page. Separating this role means the people debugging are not interrupted every few minutes by someone asking how it is going. Other roles, such as a scribe who keeps a running timeline of actions and observations, appear on larger incidents. On a small team at two in the morning, one person may wear several hats, but the roles are still worth naming, because naming them makes it clear when someone needs to hand one off.

## Mitigation Before Diagnosis

In our hypothetical incident, the commander asks the obvious first question: what changed? Engineers check the deployment log and find that a new version of the checkout service went out about fifteen minutes before the errors began. This is not proof that the deployment caused the problem, but it is a strong lead.

Here the response diverges from what an engineer's instincts might suggest. The natural impulse is to understand the bug: open the diff, find the line that broke, write a fix. Incident response practice says to resist that impulse when a faster way to stop the damage exists. If rolling back to the previous version is quick and safe, roll back first and investigate afterward. The goal during an incident is to restore service, not to understand the cause. Understanding can happen tomorrow, in daylight, when customers are no longer affected.

The team rolls back. The error rate begins to fall within a minute or two and returns to its baseline shortly after. The commander does not declare victory immediately. They wait to confirm that the improvement is holding, check that no secondary problems have appeared, and ask support whether customer reports have stopped. Only then do they move the incident into a monitoring state, and eventually close it.

Not every incident is so cooperative. Sometimes there is no recent change to roll back, or the rollback does not help, or the cause lies in a dependency the team does not control: a cloud provider's region degrading, a third-party payment processor timing out. In those cases mitigation might mean shifting traffic to another region, disabling a feature through a configuration flag, shedding less important load to protect the critical path, or simply communicating clearly while waiting on someone else's fix. The principle remains the same: reduce harm first, and save the deep investigation for later.

## Communication Under Pressure

Throughout the incident, information flows in two directions. Inward, the responders share observations in a common channel, which becomes a rough timeline of the event. Good practice here is to narrate: say what you are about to do before doing it, say what you observed after, and say explicitly when you have stopped doing something. A message like "restarting the second cache node now" can prevent a colleague from simultaneously restarting the same node for a different reason.

Outward, the communications lead sends regular updates, even when there is nothing new to say. An update that says "still investigating, next update in thirty minutes" is far more reassuring to anxious stakeholders than silence, which tends to be interpreted as either panic or neglect. Updates for customers are written plainly, describing the impact in terms they will recognize and avoiding internal jargon.

## The Review That Comes After

A day or two after the incident, the team meets to review it. The written product of this meeting goes by various names, most commonly a postmortem or incident review. It typically includes a timeline, a description of the impact, an analysis of contributing factors, and a list of follow-up actions.

The defining feature of a good review is that it is blameless. This does not mean that nobody made mistakes. It means the review assumes that the people involved acted reasonably given what they knew at the time, and it asks why the system made it easy for a reasonable person to cause harm. In our example, a review might find that the faulty deployment passed all its automated tests because the tests did not exercise a particular payment method, that the deployment went to all servers at once rather than to a small fraction first, and that the alert fired only after the error rate had been elevated for several minutes. Each of these points toward a systemic improvement: better test coverage, gradual rollouts, more sensitive alerting.

The reason for blamelessness is practical rather than sentimental. If engineers expect to be punished for being involved in an incident, they will be slower to declare one, less candid about what they did, and quicker to cover their tracks. The organization loses exactly the information it most needs. Fields with long experience of high-stakes failure, such as aviation and medicine, reached similar conclusions well before software did.

The final test of an incident process is whether its follow-up actions actually get done. A review that produces a thoughtful list of improvements, none of which are ever prioritized, is a ritual rather than a practice. The teams that get better over time are the ones that treat those follow-ups as real work, scheduled and tracked like any other, so that the next two-in-the-morning alert has a slightly smaller chance of happening at all.

# Why Software Estimates Go Wrong

A product manager asks a simple question at the end of a planning meeting: how long will the export feature take? The engineer thinks about it. There is a button to add, a query to write, a file format to generate, maybe a background job if the exports get large. Three days, perhaps four. Call it a week to be safe. The feature ships five weeks later, after a detour through character encoding problems, a permissions model nobody had fully understood, a performance issue with the largest customers' data, and a review cycle that stalled over a holiday. Nobody was lazy. Nobody lied. The estimate was simply wrong, in the direction that estimates are almost always wrong.

This is so common in software that it has become a running joke, and the joke obscures how strange it is. Engineers are trained, numerate people, often good at reasoning about systems. Many of them have been burned by optimistic estimates dozens of times. And yet the next estimate is, very frequently, optimistic again. Understanding why requires looking at several distinct forces that happen to push in the same direction.

## The Shape of the Unknown

The first problem is structural. When an engineer estimates a task, they are mostly estimating the work they can see. They picture the steps and add them up. But much of the time in a software project goes to work that nobody could see at the outset: a library that turns out to have a bug, an edge case in the data that breaks an assumption, a dependency on another team whose priorities lie elsewhere. These surprises are not rare accidents. They are the normal texture of building something that has not been built before.

What makes this especially damaging is that surprises are lopsided. A task that was estimated at three days can sometimes finish in two, if things go unusually smoothly. It cannot finish in negative time. But it can easily take ten days, or twenty, if things go badly. The distribution of actual outcomes has a long tail stretching to the right. When an engineer gives a single number, they tend to name something near the most likely outcome, the peak of that distribution. The average outcome, though, sits to the right of the peak because of the tail, and across many tasks it is the average that determines how long the project takes.

Add up a dozen tasks, each estimated at its most likely duration, and the total will be too low almost every time, because the overruns on the tasks that went badly are not offset by equivalent underruns on the ones that went well. This is not a matter of an individual's judgment. It is arithmetic.

## The Planning Fallacy

The second problem is psychological. The psychologists Daniel Kahneman and Amos Tversky described what they called the planning fallacy: the tendency of people to underestimate how long their own tasks will take, even when they know that similar tasks have run over in the past. People planning a project tend to imagine a single scenario in which things go roughly as intended, and they estimate from inside that scenario. They do not naturally consider the many ways things could go differently.

The planning fallacy has a peculiar feature: knowing about it does not seem to cure it. Douglas Hofstadter captured the self-referential flavor of the problem in a law named after himself, which holds that things always take longer than you expect, even when you take this law into account. The joke lands because it is close to true. Padding an estimate to account for optimism helps a little, but the padding itself is estimated from the inside, using the same rosy picture of how things will go.

## The Cone of Uncertainty

A third problem is timing. Estimates are usually demanded at the start of a project, which is exactly when the least is known about it. Barry Boehm's work on software cost estimation, later popularized by Steve McConnell, gave this observation a memorable shape: the cone of uncertainty. At the very beginning, when a project is little more than an idea, the eventual cost could plausibly be several times larger or several times smaller than the best guess. As requirements become clearer, design decisions get made, and the first pieces get built, the range narrows. By the time the project is nearly finished, the estimate is quite accurate, which is of course when it is least useful.

The cone does not narrow by itself. It narrows because people make decisions and learn things. A project in which requirements keep changing and key design questions stay open can remain at the wide end of the cone for a very long time. This is one reason why estimates for vaguely specified work are so unreliable: the vagueness is not a minor detail that will be filled in later but the main source of uncertainty in the whole enterprise.

## Estimates, Targets, and Commitments

The fourth problem is social, and it may be the most important. In many organizations, three distinct things get blurred together. An estimate is a prediction of how long something is likely to take. A target is a date that the business would like to hit. A commitment is a promise to deliver by a certain date. These can be related, but they are not the same, and treating them as interchangeable corrupts all three.

When an engineer offers an estimate and a manager hears a commitment, the engineer learns quickly to pad. When a manager announces a target and asks for an estimate, the engineer feels pressure to produce a number that matches the target, and the estimate stops being a prediction at all. When estimates are used to evaluate performance, people learn to game them in whatever direction protects them. In each case, the number loses its value as information about the world.

There is also a feedback loop with the work itself. Work tends to expand to fill the time available, an observation usually credited to the naval historian C. Northcote Parkinson. A generous estimate does not reliably produce early delivery, because the extra time gets absorbed by polishing, scope additions, and lower urgency. A tight estimate produces late delivery for all the reasons above. The asymmetry means that across a portfolio of projects, overruns accumulate while underruns quietly disappear.

## Adding People

When a project falls behind, the instinctive response is to add people. Fred Brooks argued in the 1970s that adding manpower to a late software project makes it later, and the observation has held up well enough to become known as Brooks's law. New people need time to learn the system, and teaching them takes time away from the people who already know it. More people also means more communication paths: every new member has to coordinate with everyone already there, and the overhead grows faster than the team does. Some work simply cannot be divided. Brooks's own illustration is often paraphrased as the observation that bearing a child takes nine months no matter how many people are assigned to the task.

Brooks's law is not absolute. Adding people early, to well-separated pieces of work, can help. But adding them late, to a struggling project already tangled in its own complexity, tends to deepen the tangle.

## Doing Better Without Pretending to Precision

If estimation is so hard, what helps? Not certainty, which is not on offer, but a set of practices that make the uncertainty visible and manageable.

One is to estimate in ranges rather than single numbers, which forces the estimator to think about the right-hand tail and communicates honestly that the outcome is uncertain. Another is to take what Kahneman called the outside view: instead of reasoning from the specifics of this project, ask how long similar projects have actually taken in the past. This approach, sometimes called reference class forecasting, is uncomfortable because it ignores the details that make this project feel special, but it corrects for the optimism that those details generate.

Breaking work into small pieces helps too, not because small estimates are individually more accurate but because small pieces get finished, and finished pieces generate real data about how fast the team actually moves. Teams that measure their throughput over time can forecast from observed behavior rather than from hopeful guesses, and their forecasts tend to improve as the record grows.

Finally, it helps to treat scope as the variable that moves. If a date truly cannot slip, the most reliable way to hit it is to build the most important parts first and accept that some lower-priority features may not make the cut. This turns a failed estimate from a crisis into a negotiation, which is what it probably should have been all along. The export feature from the planning meeting might well have shipped on time in a smaller form, with the edge cases and the largest customers handled in a follow-up, if anyone had asked which parts of it mattered most before the work began.

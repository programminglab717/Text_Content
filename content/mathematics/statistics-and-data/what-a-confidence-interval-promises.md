# What a Confidence Interval Promises

A news report says that a new survey estimates the average household in a region spends a certain amount on groceries each week, "with a margin of error of plus or minus eight dollars." A clinical paper reports that a drug lowered systolic blood pressure by six points, "95% CI 2 to 10." A manufacturing engineer reports that the mean diameter of a batch of bearings is within a stated band. All three are reporting the same kind of object: a confidence interval. And most readers of all three would describe it the same way, as a range within which the true value probably lies.

That description is close to right and still subtly off. What a confidence interval actually promises is a property of the method that produced it, not of the particular range in front of you. Working through how one is built makes it clear what it can and cannot claim, and why the distinction is worth caring about.

## Building One From Scratch

Imagine you want to know the average weight of the apples in a large orchard. Weighing every apple is impractical, so you pick a hundred at random, weigh them, and find an average of 182 grams. That number, the sample mean, is your best single estimate of the orchard's true mean. But you know it is not exactly right. A different random hundred apples would have given a slightly different average.

The key question is how much the sample mean would bounce around if you repeated the sampling many times. This bouncing is described by the sampling distribution of the mean, and two facts about it make confidence intervals possible. First, it is centered on the true mean: on average, the sample mean is neither too high nor too low. Second, its spread, called the standard error, can be estimated from the sample itself. If the individual apples vary with a standard deviation of about 30 grams, then the average of a hundred apples varies with a standard error of about 30 divided by the square root of 100, or 3 grams. The square root is the reason precision is expensive: to halve the standard error you need four times as many apples.

For reasonably large samples, the sample mean is approximately normally distributed around the true mean, whatever the shape of the distribution of individual apples. That means the sample mean falls within about two standard errors of the true mean roughly ninety-five percent of the time. Turn this around: if you take your sample mean and go two standard errors in each direction, from 176 to 188 grams, you have a range that, if built this way over and over, would capture the true mean in about ninety-five percent of samples.

That range is a ninety-five percent confidence interval.

## The Subtle Part

Here is where interpretation gets slippery. Once you have computed the interval from 176 to 188, is there a ninety-five percent probability that the true mean weight of apples in the orchard lies between those numbers?

In the framework that invented the confidence interval, the answer is no. Jerzy Neyman, who developed the formal theory in the 1930s, was explicit about this. The true mean is a fixed number. It is either between 176 and 188 or it is not. There is nothing random about it. What was random was the sample, and therefore the interval. Before you drew the apples, there was a ninety-five percent probability that the interval you were about to compute would contain the true mean. After the fact, the interval is a fixed range, and the probability language no longer applies in the same way.

A useful picture is a ring toss. You throw rings at a peg you cannot see, and you know from long practice that your throws land around the peg ninety-five percent of the time. After a particular throw, the ring either encircles the peg or it does not; your ninety-five percent describes your skill, not the outcome of this throw. The confidence level is a measure of the reliability of the thrower.

Is this distinction pedantic? For many practical purposes, treating a ninety-five percent interval as a range you can be fairly confident about does no harm, and in many standard situations a Bayesian analysis with a vague prior gives a nearly identical interval with the direct probability interpretation people want. But the distinction matters when it breaks, for example when you have strong prior information that conflicts with the data, or in unusual problems where the interval can be shown to be certainly right or certainly wrong in a particular case even though the procedure has the advertised long-run coverage.

## What Makes Intervals Wide or Narrow

Three things control the width of a confidence interval, and each tells you something about the data behind it.

The first is sample size. More data shrinks the standard error and narrows the interval, but only as the square root. Going from a hundred apples to ten thousand narrows the interval tenfold, not a hundredfold.

The second is the variability of the underlying measurements. If apples in the orchard are very uniform, even a small sample pins down the mean. If they range from tiny windfalls to giants, you need more of them.

The third is the confidence level you choose. A ninety-nine percent interval is wider than a ninety-five percent interval from the same data, because to capture the true value more reliably you have to cast a wider net. There is nothing special about ninety-five percent; it is a convention, inherited from the same habit that made one in twenty the standard threshold for statistical significance. Some fields use ninety percent, others ninety-nine, and particle physicists, who test enormous numbers of hypotheses, demand far stricter standards before announcing a discovery.

A wide interval is not a failure. It is information. It says the data are compatible with a broad range of true values, and that a conclusion resting on any single number in that range would be overconfident.

## Reading Intervals Instead of Verdicts

One reason many statisticians urge reporting confidence intervals rather than bare p-values is that an interval carries more information. It shows both the estimate and its precision, in the units that matter.

Consider the blood pressure example. An interval from 2 to 10 points tells you the data are consistent with a modest effect and with a fairly substantial one, and inconsistent with no effect at all. Compare an interval from minus 1 to 13 points from a smaller study. A significance test would call the first result significant and the second not, and a careless reader might conclude that the two studies disagree. Look at the intervals and you see they overlap almost entirely; the second study simply has less data. Its best estimate is actually larger. The intervals tell a story of agreement that the verdicts obscure.

Or consider an interval from 0.1 to 0.4 points from a giant trial. Statistically significant, certainly. But the interval makes plain that the whole plausible range of the effect is clinically trivial. The p-value alone would never have told you that.

There is also a direct link between the two. A ninety-five percent confidence interval contains exactly the values that would not be rejected by a test at the five percent level. If zero is outside the interval, the result is significant at that level; if zero is inside, it is not. So an interval contains every bit of information in the significance test, and more.

## Margins of Error and Their Limits

The "margin of error" in opinion polling is usually half the width of a ninety-five percent confidence interval for a proportion. When a poll reports that a candidate has forty-eight percent support with a margin of error of three points, the implied interval is forty-five to fifty-one.

But the margin of error captures only one kind of uncertainty: the random variation from having sampled some people rather than others. It assumes the sample was drawn randomly from the population of interest, that the people asked answered truthfully, and that those who declined to respond do not differ systematically from those who did. When these assumptions fail, the error can be much larger than the reported margin, and no increase in sample size will help, because the problem is bias rather than noise. A very large biased sample produces a very narrow interval around the wrong answer.

This is a general lesson about confidence intervals. They quantify the uncertainty that the statistical model knows about. They are silent about uncertainty the model does not know about: measurement problems, selection effects, a model that is the wrong shape for the data. A narrow interval is a statement of precision conditional on the assumptions, and the assumptions deserve as much scrutiny as the arithmetic.

## A Better Habit of Mind

Perhaps the most useful thing a confidence interval does is change the question. Instead of asking "is there an effect?", which invites a yes or no, it prompts "how large might the effect be, and how sure are we?" That framing resists the false precision of a single number and the false certainty of a binary verdict.

When you meet an interval, it helps to read both ends. Ask what it would mean if the truth were at the low end, and what it would mean if it were at the high end. If both ends lead to the same decision, the data have done their job. If they lead to different decisions, the honest conclusion is that more data are needed. That is less satisfying than a headline, but it is what the evidence actually supports.

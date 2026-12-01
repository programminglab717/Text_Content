# What a P-Value Actually Says

A researcher runs an experiment comparing two fertilizers on two sets of tomato plants. The plants on fertilizer B produce, on average, a little more fruit than the plants on fertilizer A. The software prints a number: p = 0.03. Within a few minutes that number will have been translated into a sentence, and the sentence will almost certainly be wrong. Someone will say there is a three percent chance the result is a fluke, or a ninety-seven percent chance fertilizer B is better, or that the effect is "real." None of those is what the number means.

The p-value is probably the most widely reported quantity in all of empirical science, and it is also among the most widely misunderstood. That is not because it is especially complicated. It is because the question it answers is subtly different from the question people want answered, and the difference is easy to forget at exactly the moment it matters.

## The Question It Answers

Start with an assumption that nobody really believes: the two fertilizers are identical in their effect. Statisticians call this the null hypothesis. If it were true, you would still not expect the two groups of plants to produce exactly the same amount of fruit, because plants vary. Some sit in better soil, some get more sun, some just happen to be vigorous. The difference you observed could have arisen from that ordinary variation alone.

The p-value asks: if the null hypothesis were true, how often would chance alone produce a difference at least as large as the one we saw? A p-value of 0.03 says that in a world where the fertilizers are identical, differences this big or bigger would turn up in about three percent of experiments like this one.

Notice the direction of the conditional. The p-value is the probability of the data, or data more extreme, given the null hypothesis. It is not the probability of the null hypothesis given the data. Those two quantities can be wildly different. The probability that a person is a professional basketball player given that they are over two meters tall is very different from the probability that a person is over two meters tall given that they play professional basketball. Swapping the two is such a common error that it has a name, the transposed conditional, and the p-value invites it constantly.

To get from "the data would be surprising if the fertilizers were identical" to "the fertilizers are probably different," you need to know something else: how plausible a difference was before you started. If you are testing a well-established agronomic effect, a p of 0.03 is reassuring confirmation. If you are testing whether tomatoes grow better when the gardener whistles at them, the same p of 0.03 should mostly make you suspect a quirk of the experiment, because the prior odds against whistling mattering are enormous. The p-value itself is silent on this. It is computed entirely inside the hypothetical world where nothing is going on.

## Where the Number Came From

The modern p-value took shape in the early twentieth century, most influentially in the work of Ronald Fisher, the British statistician and geneticist who spent formative years analyzing crop trials at an agricultural research station in England. Fisher thought of the p-value as a flexible measure of evidence, a way of gauging how surprised one should be by a result. In his widely read textbook for working scientists he suggested that a probability of one in twenty was a convenient line below which a result might be taken seriously, though he also wrote as though the threshold should depend on circumstances and that a single significant result was a reason to repeat the experiment rather than a conclusion in itself.

Around the same time, Jerzy Neyman and Egon Pearson developed a different framework. Theirs was not about measuring evidence in a single experiment but about designing decision rules with known long-run error rates. You fix in advance how often you are willing to reject a true null hypothesis, the Type I error rate, and you design the study to have a good chance of detecting a real effect of a given size, which is its power. Then you follow the rule mechanically. The rule does not tell you how strongly this particular dataset supports anything; it tells you that if you behave this way across many studies, you will be wrong at a controlled rate.

Fisher and Neyman disagreed sharply, and at times bitterly, about which approach was right. What happened in the textbooks of the following decades was neither. The two ideas were fused into a hybrid that most working scientists learned without ever being told it was a hybrid: compute Fisher's p-value, compare it to Neyman and Pearson's fixed alpha of 0.05, and declare the result "significant" or "not significant." The hybrid inherited the exact threshold from one tradition and the interpretation of the number as evidence from the other, and in doing so it lost the caveats both men considered essential.

## The Common Misreadings

A short catalog of what the p-value is not may be more useful than any formal definition.

It is not the probability that the null hypothesis is true. That requires a prior, and the p-value has none.

It is not the probability that the result occurred "by chance." Every result involves chance; the question is whether chance alone, under one specific model, would easily produce it.

It is not a measure of how large or important the effect is. With enough data, a trivially small difference produces a tiny p-value. A drug that lowers blood pressure by a fraction of a millimeter of mercury can be overwhelmingly "significant" in a trial of a million people and medically worthless. Conversely, a large and important effect can produce an unimpressive p-value in a small study simply because there is not enough data to distinguish it from noise.

It is not the probability that the result will replicate. A study that lands at p = 0.04 has, roughly speaking, something like a coin flip's chance of producing another significant result if repeated exactly, assuming the observed effect is the true one, because half the time the noise in the second study will push the estimate down instead of up.

And a result that fails to reach significance is not evidence that there is no effect. "Absence of evidence is not evidence of absence" is a cliché precisely because the error it warns against is so common. A non-significant result from a small study is usually best read as "we could not tell."

## Why the Threshold Became a Problem

On its own terms, a p-value is a reasonable tool. The trouble comes from what happens when an entire research culture organizes itself around a single cutoff.

If journals preferentially publish results below 0.05, then researchers have strong incentives to get below 0.05. Most of the ways to do that are not fraud. They are small, defensible-seeming choices made after looking at the data: excluding a few participants who seemed not to be paying attention, trying the analysis with and without a covariate, measuring outcomes in two ways and reporting the one that worked, stopping data collection when the result looks good. Each choice alone is innocuous. Together they give the analyst many chances to find a p-value under the line, and the nominal five percent error rate quietly becomes something much higher. The statistician Andrew Gelman described this as the garden of forking paths, emphasizing that it does not require conscious fishing; the paths not taken are simply invisible in the final paper.

Meanwhile the literature fills up with results that cluster suspiciously just below 0.05, and with effects whose published sizes are inflated, because only the studies where noise happened to push the estimate upward crossed the threshold. This is sometimes called the winner's curse. The first published estimate of an effect tends to be larger than later estimates, not because effects fade but because the first one had to be large to get published at all.

## Attempts at Repair

By the 2010s these problems had become impossible to ignore, and the response took several forms. The American Statistical Association issued a formal statement on p-values in 2016, an unusual step for a professional society, laying out in plain language several of the principles above: that p-values do not measure the probability that a hypothesis is true, that scientific conclusions should not rest only on whether a threshold is crossed, and that a p-value does not measure the size or importance of an effect.

Some proposals aimed to tighten the threshold, moving the bar for claims of new discoveries from 0.05 to 0.005, on the reasoning that results just under 0.05 often correspond to quite weak evidence once plausible priors are considered. Others went the opposite direction and argued for abandoning the language of statistical significance altogether, reporting p-values as continuous quantities alongside estimates of effect size and their uncertainty. At least one psychology journal banned the reporting of p-values outright, an experiment that was widely debated and that many statisticians thought swapped one problem for another.

The more durable reforms targeted the incentives rather than the number. Preregistration asks researchers to state their hypotheses and analysis plans before seeing the data, closing many of the forking paths. Registered reports go further: a journal agrees to publish a study based on its design and question, before results exist, so a null result is as publishable as a positive one. Requirements to share data and analysis code make it possible for others to check whether a conclusion depends on one fragile choice.

## Reading One Well

None of this means a p-value is useless. A very small p-value from a well-designed, preregistered study with a large sample and a plausible hypothesis is genuinely informative. It tells you the data would be hard to explain without some real effect. The craft lies in reading it in context.

When you meet one, a few questions help. How large is the estimated effect, and what is the range of effect sizes compatible with the data? Was the analysis specified in advance, or could it have been tuned? How many other comparisons were made that are not being reported? How plausible was this effect before the study was run? Has anyone else found it?

A p-value is one honest answer to a narrow question: how surprising would these data be if nothing were happening? It was never designed to carry the full weight of a scientific conclusion. Much of the trouble of the past century came from asking it to.

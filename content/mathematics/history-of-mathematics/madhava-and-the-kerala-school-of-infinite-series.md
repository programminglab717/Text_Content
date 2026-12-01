# Madhava and the Kerala School of Infinite Series

Take the number one. Subtract a third. Add a fifth. Subtract a seventh. Add a ninth. Keep going forever, alternating signs and stepping through the odd numbers, and the running total creeps closer and closer to a quarter of pi. In European textbooks this fact has usually carried the names of Gottfried Wilhelm Leibniz and James Gregory, who found it in the second half of the seventeenth century. But it appears, stated in Sanskrit verse along with the means of correcting its painfully slow convergence, in texts written in southwestern India well over a century before either man was born. Its discoverer, as far as anyone can tell, was an astronomer named Madhava, who lived in a village near what is now Kochi in the fourteenth century.

The story of Madhava and the scholars who followed him is one of the most surprising in the history of mathematics. It raises a genuine question about what calculus is, and whether it makes sense to say that some of it was invented twice.

## A School in a Village

Kerala, the narrow strip of land between the Western Ghats and the Arabian Sea, had a long tradition of astronomical learning. Between roughly the late fourteenth and the early seventeenth centuries, a lineage of scholars working in and around a few villages there produced a body of mathematical astronomy that historians now call the Kerala school. The term is a modern convenience. The members were linked by teacher-student relationships, often within extended Brahmin families, and they passed their results down through texts and oral instruction.

Madhava of Sangamagrama, generally dated to the late fourteenth and early fifteenth centuries, stands at the head of this lineage. Very little of his own writing survives, and most of what we know of his mathematical work comes from later members of the school who attribute specific results to him. Among his successors were Parameshvara, known for decades of careful eclipse observations; Nilakantha Somayaji, whose treatise the Tantrasangraha was completed at the very beginning of the sixteenth century; and Jyeshthadeva, who in the first half of the sixteenth century wrote the Yuktibhasa, a remarkable work in Malayalam, the local language, rather than Sanskrit.

The Yuktibhasa is especially important because it does something many Indian astronomical texts did not: it gives detailed justifications. Rather than stating rules in compressed verse and leaving the reasons to oral tradition, it walks through derivations, which is how historians can see not only what the Kerala mathematicians knew but how they reasoned.

## What They Found

The results attributed to Madhava and preserved by his successors include infinite series for several fundamental quantities. There is the series for a quarter of pi described above. There are series for the sine and cosine of an angle, expressed in the terms the Indian tradition used, which match what European mathematicians later called the Taylor or Maclaurin series for those functions. And there is a series for the arc of a circle in terms of what we would call its tangent, equivalent to the series for the inverse tangent function later associated with Gregory.

These were not idle curiosities. Indian astronomy depended on accurate tables of sines, and computing those tables to high precision was a practical problem. A series that lets you compute the sine of any angle to as many places as you like, by adding up enough terms, is precisely the tool such a project needs.

The Kerala mathematicians also understood that their series for pi converged too slowly to be useful as it stood. Summing the alternating odd reciprocals for a long time still gives only a few correct digits. So they developed correction terms: expressions to add after stopping the series at some point, which accounted for most of the remaining error. They also found rearrangements of the series that converged much faster. Using such methods, Madhava is credited with a value of pi correct to around eleven decimal places, a level of precision that was not matched in Europe until the following centuries.

## How They Reasoned

The derivations in the Yuktibhasa are geometric and arithmetical rather than symbolic. To find the series for pi, for example, the argument considers a quarter of a circle inscribed in a square and divides one side of the square into a very large number of equal small segments. Lines are drawn from the center of the circle to each division point, and the corresponding small arcs of the circle are estimated in terms of the segments. Adding up these small pieces gives an expression for the length of the quarter circle as a sum, and the text then analyzes what happens to this sum as the number of segments grows without bound.

Along the way, the argument needs to know how sums of powers of the whole numbers behave when the number of terms becomes very large. The Kerala mathematicians had worked this out: the sum of the first n squares, say, is approximately a third of n cubed when n is large, with the approximation getting proportionally better as n increases. This is the same fact that underlies the integration of powers in calculus, and it plays exactly the role there that it plays here.

The text also expands certain fractions into what we would recognize as geometric series and handles the resulting repeated sums carefully. The overall style is one of controlled approximation: divide a quantity into many small parts, estimate each part, add them up, and argue about what happens when the parts become infinitely fine. That is the core move of integral calculus, and the Kerala texts make it with considerable sophistication.

## Calculus or Not?

So did the Kerala school invent calculus? The honest answer depends on what one means by the word.

There are strong reasons to say yes, at least in part. The Kerala mathematicians computed areas and lengths by summing infinitely many infinitesimal pieces, used the asymptotic behavior of power sums in essentially the way integration does, and found infinite series expansions of trigonometric functions that are among the central early results of European analysis. Some of their arguments about rates of change in astronomical contexts also resemble differentiation.

There are also reasons for caution. What made the calculus of Newton and Leibniz so powerful was not any single result but a general method: a systematic algorithm for differentiating and integrating whole classes of functions, together with the fundamental theorem linking the two operations as inverses, and, in Leibniz's case, a notation that made the method almost mechanical. The Kerala texts do not present a general calculus of that kind. Their methods are applied to specific, important problems in geometry and astronomy, brilliantly, but they are not abstracted into a general theory of functions and their rates of change.

A fair summary is that the Kerala school developed several of the central ideas and results of calculus, centuries ahead of Europe, within a different mathematical culture with different goals. Whether one calls that calculus is partly a matter of definition, and arguments about the label can distract from the substance.

## The Transmission Question

How did Europe learn about the Kerala results? The short answer is that it learned very late. The texts became known to European scholars in the nineteenth century, when a British official in Madras, Charles Whish, presented a paper in the 1830s describing the series in several Kerala works. His paper attracted little attention at the time, and the subject was largely neglected until historians of Indian mathematics took it up again in the twentieth century.

A more provocative question is whether any of these ideas could have travelled to Europe earlier and influenced the seventeenth-century development of calculus. The suggestion rests on the fact that Jesuit missionaries were active on the Malabar coast in the sixteenth century, had an interest in Indian astronomy and calendar methods, and corresponded with Europe. It is possible in principle that mathematical knowledge passed through such channels. But no document has been found showing that the Kerala series reached any European mathematician, and the European discoveries can be traced, step by step, through their own earlier work. The responsible position at present is that transmission has not been demonstrated and that independent discovery is entirely plausible, since similar problems can lead careful people to similar methods.

## A Tradition That Faded

The Kerala school did not last indefinitely. Its line of transmission seems to have thinned out by the seventeenth century, though some texts continued to be copied and studied. The broader reasons are debated and probably mundane: changes in patronage, the dispersion of the families that sustained it, and the gradual displacement of traditional astronomical learning. Its texts survived on palm-leaf manuscripts in private and temple collections, many still not fully studied.

What remains is a striking demonstration that some of the most powerful ideas in mathematics were found more than once, in different places, by people who did not know of each other. Madhava never saw a European book, and Leibniz never heard of Kerala. Both of them, faced with the problem of measuring a curve exactly, found themselves adding up an infinite alternating sum of odd reciprocals and getting a quarter of pi.

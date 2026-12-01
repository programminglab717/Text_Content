# Asking the Question Nobody Wants to Answer

Picture a survey interviewer at a kitchen table with a deck of cards. On some cards is the statement "I have used an illegal drug in the past year." On the others is the statement "I have not used an illegal drug in the past year." The respondent shuffles the deck out of the interviewer's sight, draws a card, reads it silently, and says only "true" or "false." Then the card goes back into the deck. The interviewer never learns which statement was read, and so has no idea what the answer means for this person. Yet across hundreds of interviews, the researcher can estimate how many people in the population have used drugs, and often more honestly than by asking directly.

This is randomized response, a survey technique introduced by the statistician Stanley Warner in 1965. It is one of the cleverest ideas in survey methodology, and it addresses one of the field's most stubborn problems: people do not tell the truth about things that embarrass them, implicate them, or might harm them if revealed.

## The Problem of Sensitive Questions

Survey researchers have long known that answers to sensitive questions are biased. People underreport things that carry stigma, such as drug use, heavy drinking, abortion, cheating on exams, tax evasion, and certain sexual behaviors. They overreport things that are socially approved, such as voting, attending religious services, giving to charity, and exercising. The pattern is called social desirability bias, and it is not subtle. When researchers have been able to check survey answers against records, such as comparing self-reported voting with official turnout lists, the gaps have often been considerable.

Ordinary survey precautions help somewhat. Promising confidentiality, using self-administered questionnaires rather than face-to-face interviews, letting respondents enter answers on a computer rather than speaking them aloud, and wording questions in a non-judgmental way all tend to increase reports of sensitive behaviors. But all of these approaches still ask the respondent to trust that their individual answer will be protected. Many people, reasonably, do not.

Warner's idea was to make the answer genuinely uninformative about the individual. If a respondent's answer cannot reveal their true status even to the interviewer, there is no reason to lie.

## How the Mathematics Recovers the Truth

The trick is that the randomness is controlled. The researcher knows the probabilities, even though no one knows the outcome for any particular respondent.

Suppose seventy percent of the cards say "I have used drugs" and thirty percent say "I have not." Let the true proportion of drug users in the population be some unknown number, call it p. A drug user who draws the first kind of card answers "true," and one who draws the second kind answers "false." A non-user does the opposite. So the probability that any respondent says "true" is seventy percent of p plus thirty percent of one minus p. If, after many interviews, you observe that a certain fraction of all answers were "true," you have one equation with one unknown, and you can solve for p.

For example, if forty-two percent of answers were "true," then 0.7p + 0.3(1 − p) = 0.42, which gives 0.4p = 0.12, and p = 0.3. About thirty percent of the population has used drugs, though no individual answer revealed anyone's status.

The randomizing device does not need to be cards. Coins, dice, spinners, and in some designs the respondent's birthday or the last digit of a phone number have all been used, as long as the probabilities are known to the researcher and the outcome is hidden from the interviewer.

## Variations on the Design

Warner's original version had a weakness: both statements refer to the sensitive trait, and some respondents found the logic of answering "true" to "I have not used drugs" confusing. Later researchers developed alternatives.

In the unrelated question design, the randomizer selects between the sensitive question and an innocuous one whose answer distribution is known, such as "Were you born in the first half of the year?" The respondent answers whichever question the device selected. Since the researcher knows how often the innocuous question is selected and roughly what proportion of people would answer yes to it, the sensitive proportion can be backed out.

In the forced response design, the device sometimes tells the respondent simply to say "yes" regardless of the truth, sometimes to say "no," and otherwise to answer the sensitive question honestly. If you roll a die and are told to say "yes" on a one, "no" on a six, and answer truthfully otherwise, then a "yes" might mean the person has done the thing or might mean they rolled a one. The respondent has plausible deniability; the researcher still has a solvable equation.

A related family of techniques, sometimes called item count or list experiments, takes a different route. Respondents in one group are shown a list of, say, four innocuous statements and asked how many apply to them, not which ones. Respondents in a second group see the same list plus the sensitive statement. The difference in the average count between the two groups estimates the proportion for whom the sensitive statement is true. No one ever states directly whether the sensitive item applies to them. Political scientists have used list experiments to study attitudes that people are reluctant to express openly, such as prejudice or support for controversial policies.

## The Price of Privacy

Randomized response is not free. The randomization that protects the respondent also adds noise to the data. Each answer carries less information than a direct answer would, because part of what determines it is the outcome of the coin or card rather than the respondent's true status. To achieve the same precision as a direct question, you need a substantially larger sample, and the more privacy the design provides, the larger the sample must be.

The trade-off is fundamental and can be made precise. If the probability of drawing the sensitive card is close to fifty percent, an answer reveals almost nothing about the individual, but the equation used to estimate the population proportion becomes nearly impossible to solve with any precision. If the probability is close to one hundred percent, the estimate is precise, but the protection is minimal and respondents may lie again. Designers pick a point in between.

The technique also depends on respondents understanding and trusting it. Some people suspect a trick, especially if they do not follow the logic of why their answer is protected. Some follow the instructions incorrectly. Some answer "no" regardless, because "no" feels safest even when the device told them to say "yes." Studies comparing randomized response with direct questioning have found that it often increases reports of sensitive behaviors, which suggests it reduces underreporting, but not always, and the gains vary with the population, the topic, and how well the procedure is explained. In some validation studies, where the true answers were known from records, randomized response still underestimated the truth, just by less than direct questioning did.

## A Root of Modern Privacy

Randomized response turned out to have an afterlife far beyond survey research. In the early twenty-first century, computer scientists developing formal definitions of privacy for databases arrived at a framework called differential privacy, which guarantees that the output of an analysis changes only slightly whether or not any one person's data are included. The simplest mechanism satisfying differential privacy is, in effect, randomized response: each person's data are perturbed by a known random process before being collected, so that no individual record can be trusted, while aggregate statistics remain estimable.

Several large technology companies have used local differential privacy, which follows this logic closely, to collect usage statistics from devices without learning any individual user's behavior. The United States Census Bureau adopted a differentially private method, of a different and more complex kind, to protect the confidentiality of respondents in the 2020 census, a decision that provoked debate among demographers and redistricting experts about whether the added noise compromised the accuracy of small-area counts. The argument was, in its essentials, the same trade-off Warner had identified: privacy costs precision, and someone has to decide how much of each to buy.

## The Lesson in the Deck of Cards

There is something philosophically striking about randomized response. It solves a problem of trust not by persuading anyone to trust more, but by redesigning the question so that trust is unnecessary. The interviewer does not need to promise confidentiality, because the interviewer genuinely does not know what any answer means. The respondent does not need to believe a promise, because the protection is built into the randomness.

The approach acknowledges something that survey designers sometimes prefer to ignore: that respondents are strategic people, not passive instruments, and their answers depend on what they believe will happen to them. A survey is a social interaction, and any measurement made through a social interaction is shaped by it. Warner's insight was that one could build a better measuring instrument by taking that seriously, and that the right kind of ignorance, deliberately engineered, could produce better knowledge.

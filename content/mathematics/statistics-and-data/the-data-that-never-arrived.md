# The Data That Never Arrived

During the Second World War, a group of mathematicians and statisticians in New York, working for the American military under the name Statistical Research Group, took on a stream of practical problems from the armed forces. One of its members was Abraham Wald, a mathematician who had fled Austria before the war. Among the questions the group considered was how to protect bombers from being shot down. Armor helps, but armor is heavy, and a plane cannot be armored everywhere. Where should it go?

The data available came from planes that returned from missions, and those planes carried damage, more of it on some parts of the aircraft than others. The obvious answer was to reinforce the areas that were hit most often. Wald's contribution, as the story is usually told, was to point out that this reasoning was backward. The planes being examined were the ones that survived. Damage on them showed where a plane could be hit and still come home. The places where returning planes showed little damage were the places where hits were fatal; planes hit there were not in the sample, because they were at the bottom of the sea or scattered across occupied Europe.

The popular version of this story has been simplified and embellished over the years, and Wald's actual technical work on the problem was a set of mathematical memoranda about estimating vulnerability from incomplete data, considerably more sophisticated than the single insight usually attributed to him. But the core idea is real and it is one of the most useful in all of statistics: before you analyze the data you have, ask what data you do not have, and why.

## Survivors Tell a Skewed Story

The bomber example is the canonical case of survivorship bias, which occurs whenever the units you observe have passed through a filter that is related to the thing you are measuring.

The phenomenon is everywhere once you look for it. Old buildings tend to be beautiful and solidly built, which leads to the familiar complaint that they do not make them like they used to. But the old buildings still standing are the ones that were well enough made, and well enough liked, to survive; the ugly and shoddy ones from the same era were demolished long ago. The same applies to old music, old furniture, and old books. Every era's surviving output is its best, and comparing it with everything produced today is unfair to the present.

Investment funds offer a financial version. A comparison of fund performance based on funds that exist today excludes those that performed badly enough to be closed or merged into other funds. The surviving funds, as a group, look better than the full set of funds that were available to an investor at the start of the period. Researchers studying fund returns learned long ago to construct databases that include dead funds, and the corrected results are less flattering to active management.

Business advice books often study successful companies to identify the habits that made them great. But many companies with the same habits may have failed and left no trace in the analysis. If bold risk-taking is a feature of both spectacular successes and spectacular failures, studying only the successes will make risk-taking look like a reliable path to greatness.

A frequently cited veterinary example concerns cats that fall from high buildings. Some studies of cats brought to animal hospitals after falls found that cats falling from higher floors had, in some respects, fewer severe injuries than those falling from middle floors. Several explanations were proposed, including the idea that cats falling farther have time to orient themselves and spread their bodies. But critics pointed out a possible filter: a cat killed outright by a long fall may never be brought to a veterinarian, while one that survives with injuries will be. The data on cats that reach the clinic may not represent cats that fall.

## A Formal Vocabulary for Missingness

Survivorship bias is one dramatic form of a broader problem: missing data. Nearly every real dataset has gaps. Survey respondents skip questions. Patients drop out of clinical trials. Sensors fail. Records are lost. Statisticians have developed a precise vocabulary, largely due to the statistician Donald Rubin in the 1970s, for describing why data are missing, because the reason determines what can be done about it.

Data are missing completely at random when the chance that a value is missing has nothing to do with anything, observed or unobserved. A lab sample dropped on the floor, a page of a questionnaire lost in the mail: the missing values are a random subset of all values, and analyzing only the complete cases loses precision but does not introduce bias.

Data are missing at random, a confusingly named category, when the chance of missingness depends on things that were observed but not on the missing value itself. If older survey respondents are more likely to skip an income question, but within each age group the people who skip it have the same income distribution as those who answer, then income is missing at random given age. The bias this creates can be corrected using the observed information.

Data are missing not at random when the chance of missingness depends on the missing value itself. If people with very high or very low incomes are more likely to skip the income question precisely because of their income, then no amount of information about who answered can fully recover what the non-answerers would have said. The bombers are the extreme case: whether a plane was observed depended directly on where it was hit.

The difficulty is that one cannot usually tell from the data alone which kind of missingness is present. By definition, the missing values are not there to check. Distinguishing among these cases requires knowledge about how the data were collected and why they might be absent.

## What Analysts Do About It

The simplest response to missing data is to throw away any record with a gap and analyze what remains. This is called complete-case analysis, and it is the default in much statistical software. It is unbiased only when data are missing completely at random, which is rare, and it can discard a large fraction of the data when many variables each have a few gaps.

Another common response is to fill in missing values with something plausible, such as the average of the observed values. This is simple but problematic: it makes the data look less variable than they really are, and it ignores relationships among variables. A slightly better approach predicts each missing value from the other variables in that record, but filling in a single best guess still treats the guess as if it were a real observation, which overstates certainty.

Rubin's proposed solution, multiple imputation, fills in each missing value several times, drawing each fill-in from a distribution of plausible values given the observed data. The analysis is run on each completed dataset, and the results are combined in a way that accounts for the extra uncertainty introduced by not knowing the true values. It has become a standard method in medical and social research. Likelihood-based approaches that work directly with the incomplete data are another principled option. Both rely on the assumption that data are missing at random, given the variables included in the model.

When data may be missing not at random, the honest approach is sensitivity analysis: rerunning the analysis under a range of assumptions about how the missing values might differ from the observed ones, and reporting how much the conclusions change. If a clinical trial's result holds up even under pessimistic assumptions about patients who dropped out, it is robust. If it vanishes under modest assumptions, readers should know that.

## Dropouts in Clinical Trials

Missing data are a particularly serious problem in medicine. Patients drop out of trials for many reasons: side effects, lack of improvement, feeling better, moving away. Many of these reasons are related to how the treatment is working, which means the missingness is unlikely to be random. If patients who are not responding to a drug drop out at higher rates, an analysis of those who completed the trial will make the drug look better than it is. If patients drop out of the placebo group because they recover, the reverse can happen.

Regulators have paid increasing attention to this. Guidance for clinical trials emphasizes preventing missing data through careful trial design and follow-up, and analyzing it with methods whose assumptions are stated explicitly. The best defense is often unglamorous: making it easy for participants to remain in the study and keeping in touch with those who stop treatment so that their outcomes can still be recorded.

## The Habit of Asking

The most valuable thing survivorship bias teaches is not a technique but a reflex. Before trusting a pattern in data, ask how the data came to be in front of you. Who or what had to survive, respond, return, or be recorded in order to be counted? What would the excluded cases look like, and is there any reason to think they would look different?

The question is uncomfortable because it often has no good answer. The missing bombers cannot be inspected. The dead funds cannot be revived. The patients who left a trial without a final measurement cannot be measured retroactively. But asking the question changes how the data should be interpreted, even when it cannot be fully resolved. Wald's real lesson was not about armor. It was that the silence in a dataset is part of the data, and sometimes the loudest part.

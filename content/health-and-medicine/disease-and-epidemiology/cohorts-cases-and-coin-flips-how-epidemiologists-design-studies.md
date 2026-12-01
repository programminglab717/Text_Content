# Cohorts, Cases, and Coin Flips: How Epidemiologists Design Studies

Suppose a doctor notices that several patients with a rare lung cancer all worked at the same factory. Or that people who drink a lot of coffee seem to live longer. Or that a new drug, given to a handful of patients, appears to help. Each observation suggests a question about cause and effect, and each could be badly misleading. The factory workers might all have smoked heavily. The coffee drinkers might be wealthier, healthier people to begin with. The patients on the new drug might have improved anyway. Epidemiology is, among other things, a discipline built around the problem of telling real causes apart from coincidences and confusions. Its main tool is study design, the deliberate choice of whom to compare, how, and when.

This guide walks through the major designs, what each can and cannot tell you, and the traps that every one of them must avoid.

## The Central Problem: Confounding

Almost every difficulty in epidemiology comes back to one issue. To know whether an exposure causes a disease, you would ideally compare the same people in two parallel worlds, one where they were exposed and one where they were not. That is impossible, so researchers compare different groups of people instead, and different groups differ in many ways besides the exposure of interest.

A confounder is a third factor that is associated with both the exposure and the outcome and therefore creates, hides, or distorts an apparent link between them. A classic example: carrying matches is associated with lung cancer. Matches do not cause cancer; smokers carry matches, and smoking causes cancer. In that case the confounder is obvious. In real research it frequently is not. People who take vitamins, exercise, or follow medical advice tend to differ from those who do not in income, education, diet, and many unmeasured habits, a pattern sometimes called the healthy user effect. Any study comparing them has to grapple with the possibility that these background differences, not the vitamin or the exercise, explain the result.

The designs below differ largely in how they handle this problem.

## Descriptive Studies and Their Limits

The simplest studies describe. A case report documents a single unusual patient; a case series gathers several. These can be enormously valuable as alarms. Early reports of a rare pneumonia and a rare cancer in young gay men in the United States in 1981 were the first public sign of the AIDS epidemic. Reports of a cluster of severe limb malformations in babies helped expose the harms of thalidomide around 1961. But descriptive studies have no comparison group, so they can suggest but not test a causal claim.

Cross-sectional studies take a snapshot of a population at one moment, measuring exposures and outcomes simultaneously. National health surveys that measure blood pressure, weight, and smoking in a sample of the population are examples. They are good for estimating how common a condition is, its prevalence, but weak for causation, because it is often unclear which came first. If people with back pain exercise less, did inactivity cause the pain, or did the pain cause the inactivity?

Ecological studies compare whole populations rather than individuals: countries with higher average fat intake might have higher rates of a particular cancer. They are cheap and can generate hypotheses, but they are vulnerable to the ecological fallacy, the error of assuming that a relationship observed across groups holds for the individuals within them. The country with more fat consumption may also differ in screening rates, life expectancy, and much else.

## The Cohort Study

A cohort study identifies a group of people, measures their exposures, and follows them forward in time to see who develops the outcome. Because exposure is measured before the disease appears, the sequence of events is clear, and the study can calculate the incidence of disease, how many new cases occur over a period, in exposed and unexposed people. The ratio of those incidences, the relative risk, expresses how much the exposure raises or lowers the chance of disease.

Some of the most important findings in public health have come from cohorts. Richard Doll and Austin Bradford Hill, having already found an association between smoking and lung cancer, began following a large group of British doctors in the early 1950s, recording their smoking habits and later their causes of death. The study continued for half a century and documented not only the link with lung cancer but smoking's effects on heart disease, other cancers, and overall life expectancy, along with the benefits of quitting. The Framingham Heart Study, tracking residents of one Massachusetts town since 1948, did similar work for cardiovascular risk factors.

Cohorts have weaknesses. They are expensive and slow, especially for rare diseases or those that take decades to develop; you may need to follow tens of thousands of people for years to observe enough cases. People drop out, and if those who leave differ from those who stay, the results can be biased. And because people choose their own exposures, confounding remains a constant concern. Researchers measure known confounders and adjust for them statistically, but they cannot adjust for factors they did not measure or did not think of.

A historical, or retrospective, cohort uses records collected in the past, such as employment files at a factory, to reconstruct exposure and then traces what happened to the workers. This can be much faster, at the cost of depending on whatever information was recorded at the time.

## The Case-Control Study

For rare diseases, the case-control design turns the logic around. Instead of starting with exposure and waiting for disease, it starts with people who already have the disease, the cases, and compares them with similar people who do not, the controls. Researchers then look backward to see whether the cases were more likely to have been exposed.

Doll and Hill's first smoking study, published in 1950, used this design, interviewing lung cancer patients in London hospitals and comparing their smoking histories with those of patients admitted for other conditions. Around the same time, Ernst Wynder and Evarts Graham reported similar findings in the United States. The design is efficient: a study of a few hundred cases can investigate a disease that would require following enormous numbers of people in a cohort. Case-control studies have identified the links between diethylstilbestrol taken in pregnancy and a rare vaginal cancer in daughters, between aspirin given to children with viral illnesses and Reye's syndrome, and between infant sleeping position and sudden infant death.

The design has its own pitfalls. Choosing controls is difficult; they must come from the same population that produced the cases, or the comparison is meaningless. Recall bias is a perennial problem, since people who have developed a serious disease may search their memories more thoroughly for possible causes than healthy controls do. Mothers of children with birth defects, for example, may remember medications taken during pregnancy more completely than mothers of healthy children. And because case-control studies begin with the outcome, they cannot directly measure incidence; they estimate the odds ratio, which approximates the relative risk when the disease is rare.

## The Randomized Controlled Trial

The most powerful answer to confounding is randomization. In a randomized controlled trial, researchers assign participants to receive the intervention or a comparison by a chance process, the modern equivalent of a coin flip. With enough participants, randomization tends to balance every characteristic between the groups, including the ones nobody thought to measure. Any difference in outcomes can then be attributed, with quantifiable uncertainty, to the intervention itself.

A trial of streptomycin for tuberculosis organized by Britain's Medical Research Council in the late 1940s, with Bradford Hill as its statistician, is often cited as the first modern randomized clinical trial. Refinements followed: placebo controls, so that the comparison group receives an identical-looking inert treatment; blinding, so that neither participants nor assessors know who received what; and pre-registration of the study's plan, so that researchers cannot quietly change their outcomes after seeing the data.

The value of randomization was illustrated sharply by hormone replacement therapy in postmenopausal women. Large observational studies had suggested that women who took hormones had less heart disease, and the therapy was widely prescribed partly for that reason. When large randomized trials were eventually carried out, they did not find the expected protection against heart disease and found increases in some other risks. The likeliest explanation is that women who chose hormone therapy in the observational studies were healthier and wealthier in ways the analyses could not fully account for.

Trials have limits too. Many questions cannot ethically be randomized; no one can assign people to smoke for thirty years. Trials are expensive and often too short or too small to detect rare harms or long-term effects. Their participants may be healthier or more homogeneous than the patients who will eventually use the treatment, raising questions about how well results generalize.

## Weighing the Evidence

Since no single design is perfect, epidemiologists build cases from many studies of different types. Consistency across designs with different weaknesses is persuasive: if cohort studies, case-control studies, and laboratory experiments all point the same way, it becomes hard to explain away the result through a single bias. In 1965, Bradford Hill set out a list of considerations for judging whether an association is causal, including its strength, consistency, specificity, the correct sequence in time, a dose-response relationship, biological plausibility, coherence with other knowledge, experimental evidence, and analogy. He presented them not as a checklist but as aids to judgment, and they are still widely taught in that spirit.

Newer methods have added to the toolkit. Mendelian randomization uses genetic variants that influence an exposure, such as genes that affect cholesterol levels, as natural experiments, since genes are assigned at conception largely independently of later lifestyle. Natural experiments exploit policy changes or geographic accidents that alter exposure for some people but not others. Each comes with its own assumptions.

The doctor who noticed the factory cluster, the coffee researcher, and the clinician with the promising drug all face the same discipline. The observation is only the beginning. Turning it into knowledge means choosing a comparison that can rule out the most plausible alternative explanations, and being honest about the ones it cannot.

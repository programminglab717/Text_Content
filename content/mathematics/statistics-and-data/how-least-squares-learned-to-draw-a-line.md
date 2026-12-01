# How Least Squares Learned to Draw a Line

On the first night of 1801, the astronomer Giuseppe Piazzi, working in Palermo, noticed a faint point of light that moved slightly against the background stars from one night to the next. He followed it for several weeks, recording its position, until it drew too close to the glare of the sun to observe. By then he had tracked it across only a small arc of sky. The object, eventually named Ceres, was the first asteroid ever found, and it had promptly vanished.

Astronomers across Europe wanted to find it again when it emerged on the other side of the sun months later. The problem was that a few weeks of observations, each slightly imprecise, covered so little of the orbit that the standard methods of the day could not pin down where it would reappear. A young German mathematician named Carl Friedrich Gauss took up the problem. His prediction, worked out with methods he did not fully publish at the time, pointed observers to the right part of the sky, and Ceres was recovered near the end of that year close to where he said it would be.

Part of what made Gauss's prediction work was a principle for combining imperfect measurements: choose the answer that makes the sum of the squared discrepancies as small as possible. That principle, least squares, became the foundation of regression, which is to say the foundation of most of the ways that scientists, economists, and engineers fit models to data.

## Too Many Equations

The problem least squares solves is old and common. You have more measurements than unknowns, and the measurements do not quite agree.

Suppose you want to know the relationship between the length of a metal rod and its temperature, and you believe it is a straight line: length equals some base length plus some rate times temperature. Two measurements at two temperatures would determine the line exactly. But you have twelve, and because every measurement carries a little error, no single straight line passes through all twelve points. Every line you might draw misses some of them. Which line is best?

Eighteenth-century astronomers and geodesists faced this constantly. Determining the shape of the Earth from measurements of meridian arcs, or the orbit of a planet from many sightings, meant reconciling dozens of slightly inconsistent observations. Various ad hoc methods were in use. Some averaged particular subsets of the equations. Roger Boscovich, the Croatian Jesuit scholar, proposed choosing the line that minimized the sum of the absolute values of the errors, subject to a constraint, an idea that was sound but awkward to compute by hand.

## Legendre's Appendix and Gauss's Claim

The first published statement of least squares appeared in 1805, in an appendix to a work on comet orbits by the French mathematician Adrien-Marie Legendre. He presented it plainly as a convenient method: of all the ways to distribute the errors among the equations, minimizing the sum of their squares had the merit of leading to a system of linear equations that could be solved directly. He noted that it produced a kind of equilibrium among the errors, preventing any one from dominating, and that in the simplest case, measuring a single quantity repeatedly, it reduced to taking the ordinary average.

Four years later Gauss published his own account in a treatise on the motion of celestial bodies, and stated that he had been using the method since the mid-1790s. Legendre was offended, and the priority dispute that followed was one of the more famous of its kind. Historians generally accept that Gauss had indeed used the method earlier, including in the Ceres computation, but that Legendre was the first to publish it and to present it clearly.

What Gauss added, beyond the claim of priority, was a justification. He asked under what assumptions about measurement errors least squares would be the best possible method, and he showed that it was the natural choice if errors followed a particular bell-shaped law, the one we now call the normal or Gaussian distribution. Later he gave a different and in some ways more satisfying justification that did not depend on the errors being normal at all: among all methods that produce estimates as linear combinations of the observations and are unbiased, least squares gives the estimates with the smallest variance. This result, extended by the Russian mathematician Andrey Markov, is known as the Gauss-Markov theorem, and it remains the standard theoretical defense of the method.

Pierre-Simon Laplace, working in parallel, connected these ideas to his version of what would become the central limit theorem, giving a reason why errors that arise as the sum of many small independent disturbances should be approximately normal. Between the three of them, the method acquired both a practical recipe and a theoretical rationale within a couple of decades of its first appearance.

## Why Squares

The choice to square the errors, rather than take their absolute values or some other function, invites the question of whether it is arbitrary. In part, it is. Squaring has several conveniences. It makes all errors positive, so that misses above and below the line do not cancel. It produces a smooth function whose minimum can be found with calculus, leading to equations that can be solved exactly. And it connects neatly to the arithmetic mean and to the normal distribution.

But squaring also has a cost. It penalizes large errors much more heavily than small ones. An error of ten counts a hundred times as much as an error of one. This means that a single wildly wrong measurement, a misread instrument or a transcription slip, can pull the fitted line substantially toward itself. Least squares is, in the technical phrase, not robust. Boscovich's absolute-value approach, rediscovered and given efficient computational methods in the twentieth century, is much less sensitive to such outliers, and a family of robust regression methods now exists to handle data where gross errors are a concern.

## From the Heavens to Human Affairs

For most of the nineteenth century least squares remained largely a tool of astronomy and geodesy, used to reduce observations of physical quantities. Its move into the study of biology and society came through a different route.

Francis Galton, studying the inheritance of traits such as height in the 1880s, plotted the heights of children against the heights of their parents and noticed that the relationship could be summarized by a straight line, but one whose slope was less than one: children of unusually tall parents tended to be tall, but less extremely so. He called the phenomenon regression, and the name stuck to the line itself, which is why fitting a line to data is still called regression analysis even when nothing is regressing toward anything. Galton's protégé Karl Pearson, and the statistician George Udny Yule, worked out the mathematics in terms of correlation coefficients and showed that the regression line Galton had drawn by eye was the same as the line least squares produced.

Yule pushed further. Around the turn of the twentieth century he used multiple regression, fitting an outcome against several explanatory variables at once, to study the causes of pauperism in English districts, asking how changes in the relief policies of local authorities related to changes in poverty while accounting for population changes and the age structure of the district. It was an early attempt to use least squares to separate the influence of several factors acting together in social data, and it raised questions about causation and confounding that the field is still working through.

## What a Fitted Line Says

The appeal of regression is that it compresses a cloud of points into a few numbers. The slope tells you how much the outcome changes, on average, per unit change in a predictor. In multiple regression, each coefficient tells you how much the outcome changes per unit of that predictor while the others are held fixed, at least in the statistical sense of fitting them all simultaneously.

The danger is that these numbers look more definitive than they are. A regression slope describes an association in the data. It becomes a causal effect only under strong conditions: that all relevant confounders have been included, that the relationship has the shape the model assumes, that the predictors were measured accurately. A model that is linear when the truth curves will produce a slope that is a compromise across the range of the data and may be badly wrong at either end. A model fitted to data covering one range of conditions says little about conditions outside that range, and extrapolating a line beyond its data is one of the most reliable ways to produce a confident wrong answer.

The leftovers, the residuals, carry much of the useful information. Plotting what the line failed to explain often reveals curvature, unequal scatter, clusters, or individual points with outsized influence. Experienced analysts look at residuals before they look at coefficients.

## The Method That Ate Statistics

Two centuries after Legendre's appendix, least squares sits beneath an astonishing share of quantitative work. Analysis of variance, the core of experimental statistics, is a form of least squares regression. Much of econometrics is regression with elaborations for the particular ways economic data misbehave. Curve fitting in physics and engineering, calibration of instruments, and the training of many simple machine learning models all reduce to minimizing a sum of squared errors, often with additional terms to prevent the fit from chasing noise.

It persists partly because it works and partly because it is mathematically tractable in a way that alternatives are not. The equations it produces can be solved in one step with linear algebra, and modern computers can solve systems with millions of observations almost instantly. Much later work in statistics has been an effort to understand when least squares fails and to build alternatives for those cases. But the default, the first thing anyone tries, is still the method that found a lost asteroid.

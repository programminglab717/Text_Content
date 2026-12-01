# Finding the Best: A Practical Guide to Optimization

In 1613, preparing for his second wedding, Johannes Kepler bought wine for the celebration and watched the merchant measure the barrels. The method was crude: a rod was pushed diagonally through the bung hole to the far edge of the bottom, and the length of rod that went in determined the price, regardless of the barrel's proportions. Kepler, who had spent years extracting the laws of planetary motion from astronomical tables, was troubled. Barrels of different shapes could give the same rod reading while holding different amounts of wine. He went home and wrote a treatise on the volumes of barrels, and in the course of it he noticed something subtle. Near the barrel shape that held the most wine for a given diagonal, small changes in the proportions made almost no difference to the volume. The maximum was flat on top.

That observation, made decades before calculus was invented, contains the central idea of optimization. At the best point, the rate of change is zero. This guide covers how that idea is put to work, with one variable and with many, and the traps that wait for anyone who uses it carelessly.

## The Basic Method: Look for Flat Spots

Suppose you want to maximize or minimize some quantity that depends on a single variable: the volume of a box made by cutting squares from the corners of a sheet of cardboard and folding up the sides, say, as a function of the size of the squares. Graph the volume against the cut size. If the squares are tiny, the box is nearly flat and holds almost nothing. If they are huge, the base shrinks to nothing. Somewhere in between, the volume peaks.

At the peak, the graph is momentarily level. To its left the curve was rising, to its right it is falling, and at the top itself the tangent line is horizontal. In the language of calculus, the derivative is zero. So the procedure is: write the quantity as a function, differentiate it, set the derivative equal to zero, and solve. The solutions are called critical points, and the optimum, if it lies in the interior of the allowed range, must be among them.

Pierre de Fermat used a version of this reasoning in the 1630s, before the formal machinery existed. His method, which he called adequality, compared the value of a quantity at a point with its value at a slightly shifted point and treated the two as nearly equal at an extreme. It amounts to setting a derivative to zero, and Fermat applied it to problems of maxima, minima, and tangents.

Kepler's flat-top observation is the practical side of this mathematics. Because the derivative is zero at an optimum, small errors in the input produce only very small changes in the output, in fact changes proportional to the square of the error rather than to the error itself. A manufacturer who gets the box proportions slightly wrong loses almost nothing. This is good news for practical work and also a warning: since nearly optimal designs perform almost as well as the optimum, the effort spent chasing the exact optimum is often wasted.

## Telling Peaks From Valleys

A zero derivative signals a flat spot, but flat spots come in several kinds. The top of a hill is flat, and so is the bottom of a valley. So is a point where the curve pauses on its way up, like a step on a staircase, before continuing to rise. The equation "derivative equals zero" finds all of these without distinguishing among them.

The second derivative helps. If the curve is bending downward at the critical point, like an upside-down bowl, the point is a local maximum. If it is bending upward, like a bowl, the point is a local minimum. If the second derivative is zero, the test is inconclusive and you must look more closely. In practice, many people simply evaluate the function at each critical point and compare the values, along with values at the boundaries of the allowed range.

Those boundaries matter. A business deciding how many units to produce may find that profit increases right up to the capacity of its factory. In that case the derivative is never zero within the allowed range, and the optimum is at the edge, where the constraint binds. The calculus method finds interior optima; endpoints have to be checked separately. Forgetting the boundaries is one of the most common mistakes in applied optimization.

## Many Variables: The Gradient

Most real optimization problems depend on more than one variable. The shape of a container depends on height and radius. A portfolio's risk and return depend on how much is invested in each of many assets. The performance of an aircraft wing depends on dozens of geometric parameters.

With several variables, the condition for an interior optimum becomes the requirement that the gradient be zero: the rate of change in every direction must vanish simultaneously. Each partial derivative, the rate of change with respect to one variable while the others are held fixed, is set to zero, giving a system of equations to solve together.

Classifying critical points becomes richer. Besides peaks and valleys, there are saddle points, which are maxima along one direction and minima along another, like the center of a horse's saddle or a mountain pass. A hiker standing at a pass is at the highest point of the route across the ridge and the lowest point of the ridge itself. The gradient is zero there, but it is neither the top nor the bottom of anything overall. The multi-variable version of the second derivative test examines a matrix of second derivatives, called the Hessian, to tell these cases apart.

## Optimizing Under Constraints

Often the variables are not free. A fence of fixed total length must enclose the largest possible field. A container must hold a fixed volume using the least material. A household must maximize satisfaction subject to a budget. These are constrained optimization problems, and the elegant tool for them is the method of Lagrange multipliers, developed by Joseph-Louis Lagrange in the eighteenth century.

The geometric idea runs like this. Picture the contour lines of the quantity you want to maximize, and the curve representing the constraint. Walk along the constraint curve. As long as you are crossing contour lines, you can improve by continuing. At the optimum you stop crossing them: the constraint curve just touches a contour line tangentially. At that point the gradient of the objective and the gradient of the constraint are parallel, each a multiple of the other. Writing that condition down, together with the constraint itself, gives a system of equations whose solutions are the candidates. The multiplier, the factor relating the two gradients, has a useful interpretation of its own. It tells you how much the optimum would improve if the constraint were loosened slightly, and economists call it a shadow price.

The oldest constrained optimization problem on record is said to be Dido's. According to legend, the founder of Carthage was offered as much land as could be enclosed by an oxhide, cut the hide into a long thin strip, and laid it out in a curve to enclose the largest possible area. The answer to the general version, enclosing the most area with a given length of boundary, is a circle, or a semicircle when one side of the region can be a straight coastline. Proving this rigorously took far longer than anyone in antiquity could have guessed.

## When There Is No Formula: Searching

For many practical problems, the equations from setting derivatives to zero cannot be solved by hand, or the function cannot even be written as a formula. Then optimization becomes a search. The most basic method, gradient descent, starts from a guess, computes the gradient, takes a step in the direction of steepest improvement, and repeats. Newton's method uses second derivatives as well, taking larger and better-aimed steps when the function is well behaved near the optimum. When derivatives are unavailable, methods that compare function values at clusters of points, or that sample randomly, can still make progress, slowly.

All of these share a weakness: they find local optima, the best point in a neighborhood, not necessarily the best point overall. A hiker who always walks downhill in fog will reach the bottom of some valley, but not necessarily the lowest valley in the range. Restarting from many different initial points, adding randomness to escape shallow dips, or using the specific structure of the problem are the usual remedies.

There is one important class of problems where this worry vanishes. If the function is convex, shaped everywhere like a bowl with no secondary dips, and the constraints define a convex region, then every local minimum is a global one. Convex optimization has become a field of its own for exactly this reason, and engineers often work hard to reformulate their problems in convex form. When they succeed, the search is guaranteed to find the true answer.

## A Few Rules of Thumb

Write down clearly what is being optimized and what is allowed to vary before computing anything; many failures come from optimizing the wrong quantity. Check the boundaries as well as the critical points. Remember that a zero derivative identifies candidates, not answers. Be suspicious of extremely sharp optima, which tend to be fragile in practice, and grateful for flat ones, which are forgiving. And keep Kepler's barrel in mind: near the best, the landscape is level, which means that good enough is often very close to best, and that the last few percent of improvement can cost more effort than all the rest.

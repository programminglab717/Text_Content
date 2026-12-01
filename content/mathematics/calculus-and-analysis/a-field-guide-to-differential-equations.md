# A Field Guide to Differential Equations

A cup of coffee left on a desk cools quickly at first and then more and more slowly, approaching the temperature of the room without ever quite seeming to arrive. Nobody needs a formula to know this. But the shape of that cooling, steep at first and then flattening into a long tail, is the signature of one particular kind of differential equation, and once you learn to recognize it you start seeing it in drug concentrations in the bloodstream, in the discharge of a capacitor, in the decay of radioactive material, and in the fading of a struck bell. Differential equations come in species, much as birds do, and each species leaves characteristic tracks. This guide describes the most common ones, how to recognize them in the wild, and what their behavior tends to look like.

A differential equation, in the broadest terms, is a rule that relates a quantity to its own rates of change. Instead of telling you what something is, it tells you how it changes, given its current state. Solving the equation means working backward from the rule of change to the actual history of the quantity over time or space.

## The Exponential Family

The coffee follows Newton's law of cooling: the rate at which its temperature falls is proportional to the difference between its temperature and the room's. Hot coffee in a cool room has a large difference and cools fast. As the difference shrinks, so does the rate. Written in symbols, the derivative of the temperature difference is a negative constant times the difference itself.

Any equation of the form "the rate of change of y is proportional to y" belongs to the simplest and most important family. When the constant of proportionality is negative, the solution is exponential decay: the quantity falls by the same fraction in every equal time interval, giving each such process a characteristic half-life. When the constant is positive, the solution is exponential growth: the quantity grows by the same fraction in each interval and has a characteristic doubling time. Unchecked bacterial growth, compound interest computed continuously, and the early phase of an epidemic all belong here.

Field marks: the rate depends only on the current amount, the curve never changes shape when rescaled, and on a logarithmic vertical axis the graph is a straight line. If you plot your data that way and see a straight line, you are looking at a member of this family.

## The Logistic and Its Relatives

Exponential growth cannot continue forever in a finite world. Add a brake that strengthens as the population approaches some ceiling, often called the carrying capacity, and you get the logistic equation, proposed in the nineteenth century by the Belgian mathematician Pierre-François Verhulst as a model for human population. The growth rate is proportional both to the current population and to the remaining room below the ceiling.

The solution is an S-shaped curve. It starts out looking exponential, bends over at the midpoint where growth is fastest, and then levels off toward the ceiling. The same S shows up in the spread of new technologies through a market, in the progress of some chemical reactions, and in the cumulative count of cases in an outbreak that eventually burns out.

Field marks: early exponential behavior, an inflection point at half the ceiling, and a symmetric approach to saturation. Beware the identification problem, though: in the early phase, before the bend, a logistic curve is nearly indistinguishable from an exponential, so the ceiling is very hard to estimate from early data alone.

## The Oscillators

Pull a mass on a spring away from its resting position and let go. The spring pushes back with a force proportional to the displacement, and by Newton's second law that force is the mass times the acceleration, the second derivative of position. So the acceleration is a negative constant times the position. This is a second-order equation, involving the second derivative, and its solutions are sines and cosines. The mass bobs back and forth forever with a fixed frequency determined by the stiffness of the spring and the size of the mass, independent of how far you pulled it.

This is the simple harmonic oscillator, and it is perhaps the most widespread species of all, because almost any system disturbed slightly from a stable equilibrium behaves like it. A pendulum making small swings, the vibrating air column in a flute, an electrical circuit with a capacitor and an inductor, atoms jiggling in a crystal lattice: all oscillate, to a first approximation, in this way.

Add friction, a force opposing motion and proportional to velocity, and the oscillator becomes damped. Light damping gives oscillations that shrink inside an exponentially decaying envelope, the ringing of a bell. Heavy damping eliminates the oscillation entirely, so the mass oozes back to rest without overshooting. Between them lies critical damping, the fastest return without overshoot, which is what engineers aim for in door closers and car suspensions.

Add a periodic external push and you get forced oscillation, with its most dramatic feature, resonance. When the push matches the system's natural frequency, the amplitude can grow very large, limited only by damping. Soldiers are traditionally ordered to break step when crossing bridges for exactly this reason.

## Coupled Systems and the Phase Plane

Many interesting equations involve two or more quantities that influence one another. The classic example is the predator-prey model associated with Alfred Lotka and Vito Volterra in the early twentieth century. Rabbits multiply when foxes are scarce. Foxes multiply when rabbits are plentiful and starve when they are not. Each population's rate of change depends on both populations.

The solutions cycle: rabbits boom, foxes follow, rabbits crash, foxes crash, rabbits recover. A powerful way to study such systems is to stop graphing each population against time and instead plot them against each other, rabbits on one axis and foxes on the other. Each moment becomes a point in this phase plane, and as time passes the point traces a path. For the basic Lotka-Volterra model, the paths are closed loops around an equilibrium, meaning the populations repeat their cycle indefinitely.

The phase-plane picture was championed by Henri Poincaré in the late nineteenth century, and it changed the subject. Most differential equations cannot be solved with an explicit formula, but their qualitative behavior can often be read from the phase plane anyway: where the equilibria lie, whether nearby paths spiral into them or flee, whether there are closed loops representing self-sustaining cycles. Ecologists, chemists, and engineers routinely reason this way without ever writing down a solution.

Field marks of an equilibrium's type: a sink pulls nearby paths in, a source pushes them away, a saddle pulls in along one direction and expels along another, and a center is surrounded by closed orbits. Spirals indicate oscillation combined with growth or decay.

## Partial Differential Equations

Everything so far has involved quantities that change with a single variable, usually time. When a quantity depends on several variables at once, such as temperature varying across both space and time, the equation involves partial derivatives and is called a partial differential equation. Three species dominate classical physics.

The heat equation, formulated by Joseph Fourier, describes diffusion. Its solutions smooth out irregularities, and information spreads in all directions at once. Ink spreading in still water, heat spreading through a metal plate, and even certain models of stock prices obey versions of it.

The wave equation describes vibrations and waves traveling at a finite speed. Unlike the heat equation, it preserves sharp features, carrying a pulse from place to place without blurring it, at least in its idealized form. Sound, light, and ripples on a pond all obey forms of it.

Laplace's equation describes steady states, situations where nothing is changing any more: the final temperature distribution in a plate whose edges are held at fixed temperatures, or the electric potential in a region free of charge. Its solutions are as smooth as possible and take each interior value equal to the average of the surrounding values.

Field marks: one time derivative and two space derivatives suggests diffusion; two time derivatives and two space derivatives suggests waves; no time derivatives suggests equilibrium.

## Questions Worth Asking of Any Equation

When you encounter an unfamiliar differential equation, a few questions help classify it. Is it linear, meaning that solutions can be added and scaled to make new solutions? Linear equations are vastly easier, because complicated solutions can be built from simple ones, as Fourier did with sine waves. Is it autonomous, meaning the rules do not depend explicitly on time? Does it have equilibria, and are they stable?

There is also the question of whether a solution exists at all, and whether it is unique. A theorem associated with Émile Picard and Ernst Lindelöf guarantees that for well-behaved equations, a given starting state determines exactly one future. That guarantee is the mathematical form of determinism. And yet determinism does not imply predictability. Some nonlinear systems, even simple ones with only three variables like the weather model Edward Lorenz studied in the early 1960s, amplify tiny differences in starting conditions so rapidly that long-range forecasting is impossible in practice, even though the future is fixed in principle. Those systems are their own species, the chaotic ones, and they look nothing like the coffee cup, which settles calmly to room temperature no matter where it starts.

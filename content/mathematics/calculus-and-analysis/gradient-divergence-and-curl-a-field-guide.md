# Gradient, Divergence, and Curl: A Field Guide

Stand in a river a few steps from the bank and the water tells you several things at once. It pushes against your legs in a definite direction and with a definite strength. Near a rock it splits and swirls. Where a tributary joins, water seems to appear from nowhere; where the river spills over a weir, it seems to vanish downward. A leaf floating past you may drift steadily, or it may spin slowly as it goes, depending on whether the water on one side of it is moving faster than on the other. Every one of those observations corresponds to a precise idea in vector calculus, the branch of mathematics that describes quantities spread through space, and the three operations at its heart, gradient, divergence, and curl, are simply formal names for things a wader in a river can feel.

This guide introduces the inhabitants of that subject, what each one measures, how to recognize it, and the great theorems that tie them together.

## Fields: The Habitat

The basic object of vector calculus is a field, a quantity assigned to every point of a region. A scalar field assigns a single number to each point. The temperature in a room is a scalar field: every location has a temperature, and the numbers vary smoothly from the warm corner near the radiator to the cold one by the window. Air pressure across a weather map, the elevation of a landscape, and the concentration of salt in an estuary are all scalar fields.

A vector field assigns an arrow to each point, with both a direction and a magnitude. The velocity of water in a river is a vector field: at each point the water moves some way at some speed. Wind across a continent, the gravitational pull at points around a planet, and the magnetic field around a bar magnet are vector fields. When physicists draw such fields, they sprinkle little arrows across the page or trace curves that follow the arrows, as iron filings do when scattered near a magnet.

The three operations take fields as input and produce new fields that describe how the originals vary from place to place. They are the multidimensional heirs of the ordinary derivative.

## The Gradient: Which Way Is Uphill

The gradient acts on a scalar field and produces a vector field. At each point, the gradient arrow points in the direction in which the scalar quantity increases most steeply, and its length is the rate of that increase.

On a hillside, where the scalar field is elevation, the gradient at your feet points straight uphill, along the line of steepest ascent, and its magnitude is the steepness of the slope in that direction. Water flows in the opposite direction, straight down the negative gradient, which is why streams cross contour lines at right angles on a topographic map. The gradient is always perpendicular to the level curves of the field, the lines along which the quantity is constant.

In a room, the gradient of temperature points from the cold window toward the hot radiator. Heat, by Fourier's law of conduction, flows in the opposite direction, down the gradient. Air, likewise, tends to move from high pressure toward low, along the negative pressure gradient, deflected in practice by the Earth's rotation. Many physical forces are gradients of some potential energy, and the minus sign that accompanies them expresses the universal tendency of things to slide downhill in energy.

The gradient is also what makes modern optimization algorithms work. To find the lowest point of some complicated function of many variables, compute the gradient, take a small step against it, and repeat. This method, gradient descent, is how a great deal of machine learning trains its models, hunting downhill in landscapes with millions of dimensions.

## Divergence: Sources and Sinks

The divergence acts on a vector field and produces a scalar field. At each point it measures how much the field is spreading outward from that point, the net rate at which whatever the field describes is flowing out of a tiny region surrounding it.

Picture a garden sprinkler buried in a lawn, with water radiating from it in all directions. Around the sprinkler head, the flow field has positive divergence: more water leaves any small region around the head than enters it. Over a drain, the divergence is negative: more flows in than out. In a stretch of river with no tributaries and no leaks, where water is incompressible, the divergence is zero everywhere, because whatever flows into any small region must flow out again.

Divergence is therefore the mathematical form of conservation. In fluid mechanics, zero divergence of the velocity field is the statement that a liquid is incompressible. In electromagnetism, the divergence of the electric field at a point is proportional to the electric charge density there: charges are the sources and sinks of electric field lines. The divergence of the magnetic field, by contrast, is always zero, which is the mathematical expression of the observation that there are no isolated magnetic poles. Snap a bar magnet in half and you get two smaller magnets, each with its own north and south.

## Curl: Rotation

The curl acts on a vector field and produces another vector field. It measures the local rotation of the field, how much it swirls around each point. The direction of the curl is the axis of that rotation, by a right-hand convention, and its magnitude is the strength.

The leaf floating on the river is the best detector. If the water on one side of the leaf moves faster than on the other side, the leaf spins, and that spinning reveals nonzero curl. This can happen even in a river that is flowing perfectly straight, because water near the bank moves more slowly than water in midstream, so a leaf near the bank is turned by the difference. Conversely, the water spiraling around a drain can, in some idealized flows, have zero curl everywhere except at the center: a small leaf carried around such a vortex would orbit the drain while keeping its orientation fixed, like a passenger car on a Ferris wheel. Curl measures local spinning, not global circulation.

In electromagnetism, curl appears in two of Maxwell's equations. A changing magnetic field produces an electric field with curl, which is the principle behind electric generators and transformers. An electric current, or a changing electric field, produces a magnetic field with curl, which is why magnetic field lines form loops around a current-carrying wire. Fields whose curl is zero everywhere are called irrotational, and in a simple region they turn out to be exactly the fields that can be written as gradients of some scalar potential. Gravity and electrostatic forces are of this kind, which is why they conserve energy.

## The Great Theorems

The three operations would be useful on their own, but what gives vector calculus its power is a set of theorems relating what happens inside a region to what happens on its boundary. All of them generalize the fundamental theorem of calculus, which says that integrating a derivative over an interval gives the difference of the original function's values at the endpoints.

The divergence theorem, associated with Gauss and with the Russian mathematician Mikhail Ostrogradsky, says that the total divergence inside a volume equals the total outward flow across its surface. Add up all the sources and sinks in a region and you get the net flux through the boundary. This is the precise form of the common-sense idea that if water is flowing out of a box, something inside the box must be producing it.

Stokes' theorem says that the total curl across a surface equals the circulation of the field around the surface's edge. Add up all the little spins inside, and they cancel in pairs between neighbors, leaving only the net flow around the rim. A two-dimensional version, Green's theorem, does the same for flat regions in the plane. The theorem is named for George Gabriel Stokes, who set it as a problem in a Cambridge examination in the 1850s, though it had appeared earlier in a letter to him from William Thomson, later Lord Kelvin.

There is also a gradient theorem: integrating the gradient of a scalar field along a curve gives the difference in the field's values at the two ends of the curve, regardless of the path taken. This is the reason the work done by gravity on a falling object depends only on how far it drops, not on the route.

## A Note on Notation

The notation used today, with an inverted triangle called nabla standing for the operation of differentiation in each direction, owes much to Josiah Willard Gibbs and Oliver Heaviside, who in the late nineteenth century developed vector analysis as a streamlined alternative to the quaternions favored by William Rowan Hamilton and his followers. The quaternion camp fought the change, and the dispute grew sharp for a time, but vectors won because they were easier to use. Maxwell's equations, which Maxwell had originally written as a sprawling system of component equations, were recast by Heaviside into the compact set of four vector equations that physics students learn today.

In that compact form, the four equations say, in effect: electric charges are the sources of the electric field; there are no magnetic sources; changing magnetic fields curl electric fields around them; and currents and changing electric fields curl magnetic fields around them. A wader in a river, feeling the push of the current and watching leaves spin past, is already acquainted with every concept in that sentence.

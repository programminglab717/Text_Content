# Following the Current: A Walkthrough of Simple Circuits

Unscrew the cap of an old metal flashlight and you have, in your hand, a complete electrical circuit with almost nothing hidden. Two cylindrical cells sit end to end in the barrel. A spring at the bottom presses them together and against a contact at the top. A small bulb sits in a reflector, a switch on the side closes a strip of metal, and the case itself, if it is metal, carries current back from the far end of the cells to the bulb. Push the switch and the bulb lights. Every circuit, from this one to the wiring of a skyscraper, follows the same handful of rules, and the flashlight is a good place to learn them.

## The Loop Has to Close

The first rule is that current needs a complete path. Electrons in the wire do not flow out of the battery, through the bulb, and vanish. They circulate. The battery is better thought of as a pump than a reservoir: it raises the energy of charge at one terminal relative to the other, and charge flows around the external loop from the high-energy side to the low-energy side, giving up energy along the way, before the battery's chemistry lifts it back up again.

Break the loop anywhere and the flow stops everywhere, almost instantly. That is all a switch does. In the flashlight, sliding the switch presses two pieces of metal together and completes the path; sliding it back opens a gap of air, and air at these voltages is an insulator. The same is true of the light switch on your wall, the trigger of a power drill, and the transistor switches inside a computer chip, which open and close their paths billions of times a second.

The energy measure in all this is voltage, which you can think of as electrical pressure, or more precisely the energy each unit of charge gains or loses passing between two points. Current is the rate at which charge flows past a point. Resistance is how strongly a component opposes that flow. In the ordinary materials of a simple circuit, Ohm's law ties them together: the current through a component is the voltage across it divided by its resistance.

## Two Rules That Do Most of the Work

In the 1840s the German physicist Gustav Kirchhoff, then still a student, put circuit analysis on a firm footing with two principles that bear his name. They sound almost too obvious to state, but together they let you solve circuits of any complexity.

The first concerns junctions. At any point where wires meet, the total current flowing in equals the total current flowing out. Charge does not pile up in a junction or leak out of it. If three amperes arrive at a fork and two leave along one branch, the other branch must carry one.

The second concerns loops. Walk around any closed path in a circuit, adding up the voltage rises across sources and the voltage drops across components, and you will always arrive back at zero. This is conservation of energy in electrical form. A unit of charge that travels all the way around a loop returns to where it started, at the same energy it started with.

With these two rules and Ohm's law, a circuit becomes a set of equations. For the flashlight, the equations are trivial: one loop, one source, one load. But the same method handles a network of dozens of resistors and several batteries, and it is still how engineers and simulation programs begin.

## Series: One Path for Everything

Components connected end to end, so that the same current must pass through each in turn, are said to be in series. The cells in the flashlight are in series, positive tip of one pressed against the negative base of the next, and their voltages add. Two cells of about one and a half volts each give the bulb about three.

Resistances in series also add. Put two identical bulbs one after another across a battery and the total resistance doubles, so the current halves. Each bulb now has only half the battery's voltage across it, and because the power a resistor dissipates depends on both the voltage and the current, each glows far more dimly than a single bulb would on its own.

Series circuits have a characteristic weakness. Since there is only one path, any break stops everything. Older strings of holiday lights were often wired this way, a long chain of small bulbs, each running at a fraction of the household voltage. When one filament failed, the whole string went dark, and finding the culprit meant testing bulbs one at a time. Later designs added a shunt inside each bulb, a small bypass that would close the path when the filament broke, so that the rest of the string stayed lit.

Series connections are also how a circuit divides voltage. Two resistors in series across a supply split the voltage in proportion to their resistances. This arrangement, called a voltage divider, is one of the most common building blocks in electronics. The volume knob on an older radio was a variable divider: turning it slid a contact along a strip of resistive material, tapping off a larger or smaller fraction of the signal.

## Parallel: Many Paths at Once

Components connected side by side, each spanning the same two points, are in parallel. Each one sees the full voltage, and each draws its own current independently of the others. The total current from the source is the sum of the branch currents.

Your home is wired almost entirely in parallel. Every outlet and every light fixture connects across the same pair of supply conductors, so each receives the full mains voltage, and switching off a lamp in the kitchen does not dim the television in the next room. If the house were wired in series, every appliance would share the voltage with every other one, and the brightness of a reading lamp would depend on whether the refrigerator happened to be running.

Adding parallel branches lowers the total resistance the source sees, which is less intuitive than the series case. The reason becomes clear if you think of each branch as an additional lane on a road. More lanes mean more total flow for the same pressure. Two identical resistors in parallel have half the resistance of one; ten have a tenth.

This is exactly why household circuits need protection. Plug in a kettle, a space heater, and a toaster on the same circuit, and each one draws its own substantial current. Together the current in the shared supply wires can exceed what those wires are designed to carry, and they begin to heat. A fuse or circuit breaker sits in series with the supply to each circuit and opens it when the current climbs too high for too long. The breaker does not protect the toaster; it protects the wiring inside the walls.

## The Short Circuit

A short circuit is what happens when a path of very low resistance appears between the two sides of a supply, bypassing the load. With almost no resistance in the loop, Ohm's law says the current will be enormous, limited only by the internal resistance of the source and the wiring. In a flashlight, a short might drain the cells quickly and warm them noticeably. In household wiring, the available current from the grid is large enough to melt conductors and start fires in moments, which is why breakers respond to a short very quickly.

Short circuits are not always accidents. A welder deliberately creates a near-short between the electrode and the workpiece to strike an arc. A starter motor in a car has a very low resistance and draws a huge current from the battery for a few seconds. In both cases the conductors are sized for the purpose. The danger lies in a short through a path never meant to carry that kind of current.

## A Real Battery Is Not Ideal

One last refinement brings the flashlight back into focus. A real battery behaves like an ideal voltage source in series with a small internal resistance, which comes from the chemistry and the materials inside. When little current flows, the voltage at the terminals is close to the battery's nominal value. When the load draws heavily, some of the voltage is lost inside the battery itself, and the terminal voltage sags.

You can see this in the dimming of a flashlight as its cells age. Over the life of a cell, its internal resistance rises and its chemical driving force declines, so less voltage reaches the bulb. A cell that reads close to its rated voltage on a meter, which draws almost no current, may still be too weak to light a bulb, because under load its internal resistance takes too large a share. Testing a battery under load is therefore a more honest measure of its condition than testing it with no load at all.

The same principle appears in the headlights of a car dimming briefly as the engine is cranked, because the starter motor's demand pulls down the voltage of the whole electrical system. It appears in the way a long extension cord delivers slightly less voltage to a power tool at the far end, because the cord's own resistance is in series with the load. Once you know to look for it, the arithmetic of series and parallel, of junctions and loops, turns up in every wire you own.

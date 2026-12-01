# The Capacitor and the Energy Held in a Gap

In the winter of 1745 and 1746, a few experimenters in northern Europe independently tried to store electricity in a bottle of water. The idea, reasonable for the time, was that electricity was a fluid and might be bottled like any other. At Leiden in the Netherlands, in the circle around the professor Pieter van Musschenbroek, the experiment went like this: hold a glass jar of water in one hand while a wire dipped into the water connects it to a friction machine generating charge, then reach with the other hand to touch the wire. The shock that followed was so violent that Musschenbroek, describing it in a letter, said he would not willingly suffer it again. The Leyden jar, as it came to be known, was the first capacitor, and it was also the first device that could deliver a stored electrical jolt large enough to hurt.

What made it work was not the water, and not the bottling of a fluid. It was the glass. The experimenter's hand on the outside and the water on the inside formed two conductors separated by a thin insulating wall, and that arrangement, two conductors held close together with an insulator between them, is all a capacitor is.

## Two Plates and an Insulator

Picture two flat metal plates facing each other a short distance apart, with nothing conducting between them. Connect one to the positive terminal of a battery and the other to the negative. Electrons flow off the plate attached to the positive terminal and onto the plate attached to the negative one. They cannot cross the gap, so they accumulate. One plate becomes positively charged, the other negatively charged, by equal amounts.

The flow does not continue indefinitely. As charge builds, it creates an electric field across the gap and a voltage between the plates that opposes the battery. When that voltage matches the battery's, the flow stops. The capacitor is charged. Disconnect the battery and the charge stays, held in place by the mutual attraction of the opposite charges across the gap. Connect the two plates through a lamp and the charge rushes back around the circuit, lighting the lamp briefly as the capacitor empties.

The amount of charge a capacitor stores for each volt applied is its capacitance. It grows with the area of the plates, since larger plates have more room for charge, and it shrinks with the distance between them. Bring the plates closer and the opposite charges hold each other more tightly, so more charge can be packed on for the same voltage. The unit of capacitance is the farad, named after Michael Faraday, and it is an enormous unit. A pair of plates a square meter in area separated by a millimeter of air has a capacitance of only about nine billionths of a farad. Most capacitors in electronics are rated in microfarads, nanofarads, or picofarads.

## What the Insulator Contributes

Filling the gap with an insulating material other than air raises the capacitance, sometimes by a large factor. Faraday studied this effect and called such materials dielectrics. The explanation lies in what happens inside the insulator when a field is applied across it.

The molecules of a dielectric have no free electrons to conduct, but their charges can shift slightly. The electron clouds of atoms are pulled a little toward the positive plate, and molecules that already have a lopsided charge distribution, such as water, tend to rotate so their positive ends face the negative plate. The result is a thin layer of bound charge on each face of the dielectric that partly cancels the field from the plates. With the field inside weakened, the voltage across the gap is lower for the same stored charge, which means the capacitor can take on more charge before reaching the battery's voltage.

Different dielectrics suit different jobs. Thin plastic films are stable and low in loss, good for audio circuits and power applications. Ceramics with very high dielectric constants pack large capacitance into tiny chips, and modern circuit boards carry hundreds of these, smaller than grains of rice. Electrolytic capacitors use an extremely thin oxide layer grown chemically on aluminum or tantalum foil as their dielectric, giving them very large capacitance in a small can at the cost of polarity: connect one backward and the oxide can break down, sometimes dramatically.

Every dielectric also has a breakdown limit. Push the field too high and the insulator fails, a spark tears through it, and the capacitor is usually destroyed. Capacitors are rated for a maximum voltage for this reason, and choosing one involves balancing capacitance, voltage rating, size, and cost.

## Energy in the Field

A charged capacitor holds energy, and it is natural to ask where. The best answer physics gives is that the energy is stored in the electric field between the plates. Charging the capacitor means doing work to push each additional bit of charge onto a plate that already repels it. That work does not disappear. It sits in the field, ready to be released.

The stored energy grows with the square of the voltage, so doubling the voltage on a capacitor quadruples its energy. This is why high-voltage capacitors can be genuinely dangerous long after the equipment they sit in has been unplugged. Old television sets with picture tubes, microwave ovens, and the power supplies of many large devices contain capacitors that can hold a painful or lethal charge for a long time. Repair technicians discharge them deliberately before working.

Capacitors can release energy much faster than batteries, because nothing chemical has to happen; the charge is simply sitting there. A camera flash exploits this. A small battery charges a capacitor over a second or two, often with a characteristic rising whine from the charging circuit, and then the capacitor dumps its energy through the flash tube in a fraction of a millisecond. The battery alone could never deliver that power. Large banks of capacitors are used in the same way to drive pulsed lasers, to fire the coils of experimental electromagnetic launchers, and in the defibrillators that deliver a controlled shock to a fibrillating heart.

## Time, Frequency, and Filtering

When a capacitor charges through a resistor, it does not fill instantly. At first the current is large, since the empty capacitor offers no opposing voltage. As charge builds, the opposition grows and the current tapers off. The voltage rises along a smooth curve that approaches the supply voltage without quite reaching it. The speed of this process is set by the product of the resistance and the capacitance, called the time constant. A large resistor or a large capacitor slows things down.

This predictable delay is the basis of countless timing circuits. The slowly dimming dome light in a car after the door closes, the blinking of an indicator, the oscillator in a simple electronic buzzer, all can be built around a resistor and capacitor charging and discharging. Before cheap digital clocks, these circuits handled much of the timing in consumer electronics.

Capacitors also respond to frequency. Because a capacitor blocks steady current entirely, once it has charged, but lets changing currents through as it charges and discharges, it behaves like a gate that favors rapid fluctuations. At high frequencies it passes current easily; at low frequencies it resists. Engineers use this property constantly. A capacitor placed across the power supply of a circuit shunts high-frequency noise to ground while leaving the steady supply voltage untouched. A capacitor in series with a loudspeaker lets only the high notes through to a tweeter. In the power supply of almost any device that runs from the mains, a large capacitor smooths the bumpy output of the rectifier into a nearly steady voltage, filling in the gaps between the peaks.

Paired with an inductor, which resists changes in current the way a capacitor resists changes in voltage, a capacitor forms a resonant circuit that oscillates at a particular frequency. This is how radio receivers were traditionally tuned. Turning the dial rotated one set of metal vanes in a variable capacitor between another set, changing the overlapping area and therefore the resonant frequency, so that the circuit responded strongly to one station and weakly to all the others.

## Capacitors You Touch Every Day

Some of the most widespread capacitors are not discrete components at all. The touchscreen on a phone works by measuring tiny changes in capacitance. A grid of transparent electrodes beneath the glass forms an array of small capacitors, and a fingertip, being a conductor connected to a large body, alters the field near whatever point it touches. The controller scans the grid many times a second and locates the disturbance. This is why such screens do not respond to an ordinary glove or a plastic stylus but do respond to a stylus with a conductive tip.

The main memory in a computer stores each bit as the presence or absence of charge on a microscopic capacitor paired with a transistor. These capacitors are so small that the charge leaks away within a fraction of a second, so the memory must constantly read and rewrite every bit, a process called refreshing. That is the meaning of the word dynamic in dynamic random-access memory.

At the other end of the scale, supercapacitors use porous carbon electrodes with immense internal surface area and an electrolyte in which charge gathers in layers only molecules thick. They can store far more energy than conventional capacitors, though still much less than a battery of similar size, and they can charge and discharge very quickly through enormous numbers of cycles. They find work in buses and trams that capture braking energy at each stop, in backup power for memory, and anywhere a burst of power is needed more often than a battery could comfortably supply it.

From a glass jar of water in Leiden to the billions of capacitors etched into a memory chip, the principle has not changed. Two conductors, a gap, and the field between them.

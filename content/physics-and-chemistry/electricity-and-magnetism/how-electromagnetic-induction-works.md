# How Electromagnetic Induction Works

Pluck the low string on an electric guitar and nothing about the string itself makes a sound loud enough to fill a room. Unamplified, a solid-body guitar is barely audible across a table. What happens instead is that a small steel string vibrates a few millimeters above a pickup, a coil of very fine wire wrapped around a set of magnets, and the motion of the string generates a tiny alternating voltage in the coil, wobbling up and down in exact step with the vibration. That voltage travels down the cable to an amplifier. The guitar is, in effect, a set of six miniature generators, and the principle that makes it work is the same one that runs the turbines of a power station: a changing magnetic field produces an electric current.

## Flux: The Quantity That Has to Change

The key idea in induction is magnetic flux, which is a measure of how much magnetic field passes through a loop. Picture a wire bent into a ring and held near a magnet. Some of the magnet's field lines thread through the ring. If the field is stronger, more lines pass through. If the ring is larger, it captures more of them. If the ring is tilted so that its face is edge-on to the field, the lines skim past it and the flux drops toward zero. Flux combines all three factors: field strength, area, and orientation.

Faraday's law of induction says that whenever the flux through a loop changes, a voltage appears around that loop, and the size of the voltage equals the rate of change of the flux. If the loop is a closed circuit, that voltage drives a current. A coil with many turns behaves like many loops stacked together, each experiencing the same change in flux, so the voltages add. A pickup with thousands of turns of hair-thin wire produces a usable signal from a very small fluctuation.

The law has a striking feature. It does not care about the flux itself, only about how fast it changes. A powerful magnet sitting motionless inside a coil induces nothing at all. A weak magnet moved quickly induces a noticeable voltage. This is why Faraday, and others before him, initially failed to find any effect from steady magnets placed beside wires, and why the discovery, when it came, appeared only as brief kicks of a galvanometer needle at the instants a circuit was switched on or off.

## Two Ways to Change the Flux

There are two quite different physical routes to a changing flux, and it took physicists some time to see that the same law covers both.

The first is motion. Move a conductor through a magnetic field, or move a magnet past a conductor, and the flux through any loop involving that conductor changes. Here the mechanism is easy to picture. The free electrons in the metal are being carried through the magnetic field along with the wire, and a magnetic field exerts a sideways force on any moving charge. That force pushes electrons along the wire, piling them up at one end and producing a voltage. A metal rod slid along a pair of rails in a magnetic field becomes a battery for as long as it keeps moving. This is the principle of most generators: coils of wire are rotated through a magnetic field, or magnets are rotated past stationary coils, and the motion drives current.

The second route has no motion at all. Hold a coil perfectly still and change the strength of the magnetic field passing through it, for instance by switching on a current in a neighboring coil. The electrons in the stationary wire are not moving through any field, so the magnetic force on moving charges cannot be what pushes them. Yet current flows. The explanation is that a changing magnetic field creates an electric field in the space around it, and the electric field lines form closed loops circling the region where the magnetic field is changing. Any conductor placed in that region feels the electric field and carries a current. This kind of electric field is fundamentally different from the one produced by static charges, whose field lines start and end on the charges. It has no beginning and no end.

That a changing magnetic field generates an electric field, whether or not any wire is there to notice it, was one of the ideas that James Clerk Maxwell built into his equations. Combined with his own insight that a changing electric field generates a magnetic one, it implied that the two could sustain each other and travel through space as a wave. Induction, in this sense, is half of the explanation for light.

## Lenz's Rule and Why It Has to Be True

The direction of an induced current follows a simple and powerful rule, stated by Heinrich Lenz in the 1830s. The induced current always flows in the direction that opposes the change producing it.

Push the north pole of a magnet toward a coil and the induced current in the coil flows so as to make the near face of the coil a north pole too, repelling the approaching magnet. Pull the magnet away and the current reverses, making the near face a south pole that attracts the retreating magnet and resists its departure. Either way, you have to work to move the magnet.

This is not an arbitrary convention. It is conservation of energy. Suppose the rule were the other way around, so that the induced current attracted an approaching magnet. Then a small nudge toward the coil would produce a current that pulled the magnet in faster, inducing a larger current that pulled harder still. The magnet would accelerate on its own and the coil would deliver electrical energy, all from nothing. Since that never happens, the induced current must oppose the motion, and the energy delivered to the circuit must come from the work done in overcoming that opposition.

This is why a generator becomes harder to turn as more current is drawn from it. A bicycle dynamo spinning against the tire with the lamp disconnected turns almost freely; switch on the lamp and you feel the drag in your legs. In a power station, the turbine has to supply more steam, more water, or more wind to keep the generator spinning at the same speed when the demand on the grid rises. The electrical energy delivered is paid for in mechanical work, through the resistance that Lenz's rule guarantees.

## Induction Without Wires Touching

Because induction acts across space, it can transfer energy and information between circuits that are not connected at all. This is the basis of a large family of devices that most people use without thinking about.

A wireless phone charger contains a flat coil driven with alternating current. A matching coil in the back of the phone sits a few millimeters away, and the changing field from the charger induces a current in it, which the phone's electronics convert to direct current for the battery. Electric toothbrushes have used the same approach for decades, which lets them charge inside a sealed plastic body that never needs an exposed contact near water.

Contactless payment cards and transit passes take it further. The card contains a coil antenna and a small chip but no battery. When the card is held near a reader, the reader's alternating field induces enough current in the card's coil to power the chip, which then communicates with the reader by subtly varying how much energy it draws. Identification tags on library books, warehouse inventory, and pets work along similar lines.

Induction also lets engineers sense things without touching them. Many traffic signals detect waiting vehicles with a loop of wire buried in the road surface, carrying an alternating current. The large metal mass of a car above the loop changes its inductance, and a detector notices the shift. Old tape recorders and the magnetic stripes on credit cards stored information as patterns of magnetization; drawing the tape or stripe past a small coiled head induced voltages that reproduced the pattern. A dynamic microphone is a guitar pickup turned around: sound waves move a light diaphragm attached to a coil sitting in a magnetic field, and the coil's motion generates a voltage that copies the sound.

## When Nature Does the Inducing

Induction is not only an engineered effect. The Earth itself has a magnetic field, and that field is not perfectly steady. When a burst of charged particles from the Sun strikes the planet's magnetosphere during a strong geomagnetic storm, the field at the surface can fluctuate noticeably over minutes. Long conductors on the ground, such as power transmission lines, pipelines, and undersea cables, act as enormous loops, and the shifting field induces slowly varying currents in them.

For power grids this can be a serious problem. The induced currents are nearly steady compared with the alternating current the grid is designed for, and when they flow through the windings of large transformers they can push the cores toward magnetic saturation, causing overheating and distortion. A severe storm in March 1989 caused a widespread blackout across the Canadian province of Quebec in this way. Grid operators now watch space weather forecasts and have procedures for reducing vulnerability when a large storm is expected.

The same physics operates in the oceans, where salt water moving through Earth's magnetic field generates faint electric currents, and in the bodies of some animals that appear able to sense the electric fields induced as they swim. From the guitar on a stage to the storms blowing off the Sun, the rule is unchanged. Change the magnetic flux through a loop and a voltage appears around it, pointed in the direction that resists the change.

# Anatomy of a Printed Circuit Board

Pry the back off almost any electronic device and you find the same thing: a flat, stiff board, usually green, studded with black rectangles and tiny tan or gray specks, crisscrossed by faint lines that run between them like streets on a map. The black rectangles are chips, the specks are resistors and capacitors, and the lines are copper. The board itself is so ubiquitous that it rarely gets a second look. Yet it is a precisely engineered object in its own right, built in layers, drilled with thousands of holes, and designed with as much care for electrical behavior as the chips it carries. This is a portrait of that board, from the inside out.

## Before the Board

Early electronic equipment was wired by hand. Radios and other devices of the early twentieth century were built on metal chassis, with components mounted on terminal strips and tube sockets and connected by individual wires, each cut, stripped, routed, and soldered by a worker. The technique, called point-to-point wiring, produced reliable equipment in skilled hands, but it was slow, expensive, and prone to errors that were hard to find.

The idea of printing the wiring instead had been floating around since the early twentieth century in various patents. The Austrian-born engineer Paul Eisler, working in Britain, is usually credited with building a practical printed circuit, for a radio, in the 1930s and 1940s, using etched copper foil on an insulating backing. During the Second World War, printed circuits were used in the proximity fuzes of artillery shells, where small size and resistance to shock were essential. After the war the technique spread, and by the time transistors began replacing vacuum tubes, the printed circuit board had become the natural way to connect them. Automated assembly followed, and the board became the skeleton of every electronic product.

## The Core and the Copper

The heart of most boards is a material called FR-4, a composite of woven fiberglass cloth impregnated with epoxy resin. The glass gives it stiffness and strength; the epoxy binds the glass and provides electrical insulation. The "FR" refers to flame retardancy, as the resin is formulated to resist burning. Cut the edge of a board and you can often see the faint texture of the woven glass. FR-4 is not the only choice; boards for high-frequency radio work may use specialized materials with more stable electrical properties, and boards for high-power lighting may use an aluminum core to carry away heat. But for the vast run of electronics, glass-epoxy is the standard.

On this insulating core is laminated thin copper foil, and the copper is where the circuit lives. To make a simple board, a manufacturer coats the copper with a photosensitive resist, exposes it to light through a pattern of the desired traces, develops away the unwanted resist, and etches off the exposed copper with a chemical bath. What remains are the conductive traces, pads where components will attach, and broad areas of copper that serve other purposes. The process is a cousin of the photolithography used on silicon chips, though at a scale thousands of times coarser.

A single-sided board has copper on one face only. Double-sided boards have copper on both, and multilayer boards stack several patterned copper layers separated by thin sheets of partially cured resin and glass, called prepreg, all pressed together under heat until they fuse into one solid slab. A simple appliance controller might use two layers. A smartphone motherboard or a computer graphics card might use a dozen or more, with most of the copper buried inside where it can never be seen.

## Holes That Connect

Layers of copper are useless if they cannot talk to each other, and the connections between them are made by vias: holes drilled through the board and plated on the inside with copper so that they conduct.

The process begins with drilling, done by computer-controlled machines that can bore many thousands of holes per board, some far thinner than a pencil lead. The board then goes through a chemical process that deposits a thin conductive layer on the bare walls of the holes, followed by electroplating that builds up copper to a useful thickness. A plated through-hole runs from top to bottom and connects every layer it passes through that has copper at that spot.

Dense modern boards need more than through-holes. Blind vias connect an outer layer to one or more inner layers without going all the way through. Buried vias connect inner layers and never reach the surface. Microvias, drilled by laser and very small, allow connections between adjacent layers in the tightly packed boards of phones and other compact devices. Each additional kind of via adds manufacturing steps and cost, so designers use them only when the density requires it.

## The Green Coat and the White Letters

The green color most people associate with circuit boards comes from the solder mask, a layer of polymer applied over the copper everywhere except the pads where components will be soldered. Solder mask protects the traces from oxidation and accidental short circuits, and during assembly it keeps molten solder from flowing along the traces and bridging between neighboring pads. Green became the conventional color for reasons that are partly practical and partly habit; boards can be and often are made in blue, red, black, white, and other colors, and enthusiast products frequently are.

On top of the mask, a silkscreen layer prints white or other contrasting text and markings: component outlines, reference designators such as R12 or C7 that tie each part to its place on the schematic, polarity marks, logos, and version numbers. These letters are for humans, especially the technicians who assemble, test, and repair the board.

The exposed pads usually receive a surface finish to keep the copper solderable during storage. Common finishes include a thin layer of solder applied and leveled with hot air, or a thin coat of nickel and gold, which gives pads their sometimes golden appearance and provides a flat, durable surface well suited to tiny components.

## Putting the Parts On

Components connect to the board in two broad ways. Through-hole components have wire leads that pass through plated holes and are soldered on the far side. They are mechanically strong and easy to work with by hand, and they remain common for connectors, large capacitors, and anything that will be pulled or stressed.

Most modern assembly, however, uses surface-mount components, which have small metal terminals that sit directly on pads on the board's surface. Surface-mount parts can be much smaller, can be placed on both sides of the board, and are ideal for automated assembly. The process typically goes like this. A metal stencil with openings matching the pads is laid over the board, and solder paste, a mixture of tiny solder spheres and flux, is squeegeed through the openings onto the pads. A pick-and-place machine, using suction nozzles and cameras, takes components from reels and trays and sets each one onto its pads at high speed. The populated board then passes through a reflow oven, which heats it along a carefully controlled temperature profile until the solder melts, wets the pads and terminals, and forms joints. Surface tension in the molten solder even helps pull slightly misplaced components into alignment.

Solder itself has changed. For most of the twentieth century, electronics used tin-lead alloys, which melt at relatively low temperatures and form reliable joints. Regulations restricting hazardous substances in electronics, which took effect in the European Union in the mid-2000s, pushed much of the industry to lead-free alloys based on tin with small amounts of silver and copper. These melt at higher temperatures and behave somewhat differently, and the transition required changes to components, processes, and reliability testing.

## Copper as Circuit Element

At low speeds, a trace is just a wire, and the main concern is whether it is wide enough to carry its current without overheating. At the speeds of modern digital electronics, a trace becomes something more complicated: a transmission line, whose geometry determines how signals travel along it.

When a signal switches in a fraction of a nanosecond, the edge of that switch is a fast-moving wave. If the trace's electrical characteristics change along its length, or if it is not properly terminated at the end, part of the wave reflects back, distorting the signal. So designers of high-speed boards control the impedance of critical traces by carefully choosing their width, their distance from nearby reference planes, and the properties of the material between. Pairs of traces carrying differential signals, as in USB or PCI Express, must be routed side by side with matched lengths, so that both halves arrive together.

The broad sheets of copper on inner layers, the ground and power planes, are central to this. A ground plane gives every signal a nearby return path, reducing the loops that radiate electromagnetic interference and pick up noise. Power planes distribute supply voltage with low resistance and, together with the ground plane, form a distributed capacitor that helps deliver sudden bursts of current to chips. Small decoupling capacitors scattered near every chip's power pins supplement that, providing local reservoirs of charge for the instants when millions of transistors switch at once.

Board designers spend much of their effort on these invisible concerns: how many layers to use, which signals go on which layer, where the planes sit, how vias are placed so they do not disrupt return paths, how heat from power components is spread through copper pours and thermal vias. The finished board is a three-dimensional structure, with most of its interesting features hidden between layers.

That is why the green board deserves a closer look. It is not packaging. It is a component, as engineered as anything mounted on it, and a fast chip on a poorly designed board will not run at its rated speed. The streets on the map are carrying traffic that behaves like waves, and someone had to plan for it.

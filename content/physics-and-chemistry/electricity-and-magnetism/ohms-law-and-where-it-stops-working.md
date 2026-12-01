# Ohm's Law and Where It Stops Working

The equation fits on a fingernail: voltage equals current times resistance. Students meet it early, electricians use it daily, and it sits printed on the inside cover of countless textbooks as though it were a law of nature on the order of the conservation of energy. It is not quite that. Ohm's law is better understood as a description of how a particular, very common class of materials behaves under ordinary conditions. That it applies so widely is a fortunate fact about metals and a great convenience for engineers. That it fails in specific and interesting ways is the reason the modern electronic world exists.

## A Schoolteacher and His Wires

Georg Simon Ohm was a mathematics and physics teacher in Germany in the 1820s, ambitious for a university post and without the connections that usually secured one. He set out to make a name through careful experimental work on the newly discovered galvanic current, the steady flow produced by chemical batteries.

His early attempts ran into a practical difficulty. The voltaic piles of the day were unreliable; their output sagged as they ran, so that measurements taken a few minutes apart were not comparable. Ohm eventually switched to a thermocouple, a junction of two different metals that produces a small, steady voltage when one end is kept hot and the other cold. By holding one junction in boiling water and the other in ice, he had a source whose push stayed constant through an experiment. He measured the current by its effect on a magnetized needle suspended from a fine wire, and he varied the length and thickness of the conducting wires he placed in the circuit.

What he found was a clean proportionality. Lengthen the wire and the current dropped in proportion; thicken it and the current rose. The current depended on the driving force divided by a quantity that summed up the properties of everything in the loop. He published the result, along with a mathematical treatment modeled partly on Joseph Fourier's theory of heat flow, in a book in 1827.

The reception at home was cool. Some German scientists of the time distrusted mathematical theory that went beyond the experiments, and Ohm's treatment struck them as speculative. He did not get the academic recognition he had hoped for until later in life, after the Royal Society in London honored him with its Copley Medal in the 1840s. Eventually he secured a professorship in Munich, and the unit of electrical resistance carries his name.

## What the Law Actually Says

It helps to separate two ideas that often get blurred. The first is a definition. For any component, you can measure the voltage across it and the current through it and divide one by the other. Call the result resistance. This ratio always exists, for anything, at any moment, and calling it resistance tells you nothing new.

The second idea is the actual law, the empirical claim that Ohm discovered. It says that for many materials, at a fixed temperature, that ratio is constant. Double the voltage across a copper wire and you double the current. Halve the voltage and you halve it. The graph of current against voltage is a straight line through the origin, and the slope of that line does not depend on how hard you are pushing. A component that behaves this way is called ohmic.

Why should copper behave so obligingly? The modern picture treats the conduction electrons in a metal as a crowd moving through a lattice of vibrating ions. An applied voltage creates an electric field inside the wire, and the field accelerates each electron. But the electrons do not accelerate indefinitely. They scatter constantly off lattice vibrations and impurities, losing their gained momentum and starting over. The result is a slow average drift superimposed on very fast random motion. The drift velocity in a household wire is astonishingly small, often well under a millimeter per second, even though the signal that sets the electrons moving travels along the wire at a large fraction of the speed of light.

Because the scattering happens at a rate set by the material and its temperature, not by the field, the drift speed ends up proportional to the field. A stronger push produces a proportionally faster drift, and current, which is just the drift multiplied by the number of carriers, rises in step. That is the microscopic origin of Ohm's straight line.

## The First Crack: Temperature

The proportionality holds only if the scattering rate stays fixed, and the scattering rate depends on how violently the lattice is vibrating. Heat a metal and its ions jiggle harder, electrons collide more often, and resistance rises. For most pure metals the increase is roughly steady over a wide range of temperatures.

This matters because current itself produces heat. An incandescent light bulb is a good demonstration. Measure the resistance of its tungsten filament with a meter at room temperature and you get one value. Run it at full brightness, with the filament glowing at a couple of thousand degrees or more, and its effective resistance is many times higher. Plot current against voltage for the bulb and you get a curve that bends over, not a straight line. Strictly, the tungsten is ohmic at any one temperature; the bulb as a whole is not, because the operating temperature depends on the current.

Engineers exploit this effect deliberately. Thermistors are components whose resistance changes sharply and predictably with temperature, and they appear in thermostats, battery chargers, and the inrush limiters that protect power supplies when first switched on. Platinum resistance thermometers, used where precise temperature measurement matters, rely on the steady relationship between temperature and resistance in a pure metal wire.

## Where the Line Bends for Good

The more dramatic departures come from materials in which the current does not simply scale with the push. The most important of these is the semiconductor diode.

A diode is made by joining two regions of a semiconductor such as silicon, one doped to have an excess of mobile electrons and the other to have an excess of the vacancies called holes. At the junction, the two sets of carriers partly cancel, leaving a thin zone depleted of mobile charge and holding a built-in electric field. Apply a voltage in one direction and the field is reinforced; almost no current flows. Apply it the other way and, once you exceed a threshold of a few tenths of a volt for silicon, current rises steeply, growing roughly exponentially with voltage rather than in proportion to it.

This one-way, sharply curved behavior is about as far from Ohm's straight line as a component can be, and it is enormously useful. Diodes convert alternating current to direct current in every phone charger. Light-emitting diodes produce light when carriers recombine at the junction. Transistors, built from more elaborate arrangements of doped regions, use the nonlinearity to let a small signal control a large current, which is the basis of both amplification and digital switching. The entire edifice of modern electronics rests on materials that refuse to obey Ohm's law.

Gases are another example. A neon sign or a fluorescent tube carries essentially no current until the voltage across it is high enough to ionize the gas. Then the gas becomes a conductor, current surges, and the voltage across it can actually fall as the current rises. A device with that property would destroy itself in an uncontrolled runaway if connected directly to a supply, which is why every such lamp needs a ballast to limit the current. Lightning, at the far end of the scale, is the same story writ large: air is an excellent insulator until it suddenly is not.

At very low temperatures, some materials cross into superconductivity, in which resistance vanishes entirely. A current set circulating in a superconducting loop will persist without any driving voltage at all, which makes the ratio of voltage to current meaningless in the ordinary sense. Superconductors are a separate world with their own physics, but they mark the limit of the idea that every conductor offers some resistance to the flow of charge.

## Why the Law Still Matters

None of these exceptions diminishes the usefulness of Ohm's law. Wires, the resistors on circuit boards, heating elements, and the bulk of conducting material in every electrical system are ohmic to a very good approximation over their normal working ranges. When an electrician sizes a cable to keep the voltage drop over a long run acceptable, or a designer picks a resistor to set the current through an LED, they are relying on the straight line.

The law also gives the nonlinear world a language. Engineers analyzing a transistor amplifier describe its behavior near a particular operating point by a small-signal resistance, the slope of the curve at that spot, and then treat small variations as if they were ohmic. This trick of linearizing a curved response around a working point lets the vast machinery of linear circuit analysis apply to devices that are fundamentally nonlinear. It is one of the reasons Ohm's simple proportion is still taught first.

It is worth noticing, too, that Ohm's experiments succeeded partly because of what he chose to measure. He used metal wires at roughly steady temperatures, driven by a gentle and stable thermoelectric source. Had he worked with the crude early batteries, or with a gas discharge, or with one of the mineral crystals that later served as detectors in the first radio receivers, he might have found curves instead of lines and drawn no general conclusion at all. Science often advances by isolating the simple case first. Ohm found the simple case, described it exactly, and left later generations to discover how much more interesting the complicated cases would turn out to be.

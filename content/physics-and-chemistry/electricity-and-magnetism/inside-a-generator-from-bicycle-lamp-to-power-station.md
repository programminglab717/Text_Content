# Inside a Generator, from Bicycle Lamp to Power Station

The bottle dynamo on an old bicycle is about the size of a thumb. A small knurled wheel at its tip presses against the sidewall of the tire, and as you ride, the wheel spins a magnet inside a coil of wire. The headlamp glows dimly at walking pace, brightens as you pick up speed, and goes dark the moment you stop at a junction. Pedaling feels slightly heavier with the lamp on than with it off. Everything a generator in a power station does, this little device does too, at a scale perhaps a hundred million times smaller. Taking the two apart side by side is a good way to see how mechanical motion becomes electricity.

## The Core Principle

A generator works by changing the magnetic flux through a coil of wire. Whenever the amount of magnetic field threading through a loop changes, a voltage appears around the loop, and if the loop is part of a closed circuit, a current flows. The faster the change, the larger the voltage. Spinning a magnet next to a coil is the simplest way to make the flux change continuously: as the magnet's north pole swings toward the coil, the flux grows; as it swings away and the south pole approaches, the flux reverses. The result is a voltage that rises, falls, reverses, and rises again in a smooth wave.

Every generator, regardless of size, has two magnetic parts in relative motion. One part creates the magnetic field. The other carries the coils in which the voltage is induced. Which one moves is a design choice. In the bicycle dynamo, the magnet spins and the coil stays still. In some generators, the coils spin inside a fixed field. The physics does not care which is which, only that the flux through the coils keeps changing.

The other unavoidable feature is the drag. When current flows in the coils, it creates its own magnetic field, and that field always opposes the motion that produced it. This is how energy is conserved: the electrical energy delivered to the lamp must come from the mechanical work of turning the shaft. On the bicycle, it comes from your legs. In a power station, it comes from steam, falling water, or wind.

## Getting the Current Out

The induced voltage in a rotating system naturally alternates, because the coil sees north and south poles in turn. That raises a practical question about connections. If the coils are stationary, as in the bicycle dynamo, wires can simply be attached to them. If the coils rotate, something has to carry the current from a spinning shaft to a stationary circuit.

There are two classic solutions. Slip rings are continuous metal rings mounted on the shaft, one connected to each end of the rotating coil, with stationary carbon brushes pressing against them. Current passes through the sliding contact, and the alternating voltage arrives at the output unchanged. A generator built this way produces alternating current and is called an alternator.

The commutator is the alternative. Instead of continuous rings, it uses a ring split into segments, arranged so that the brushes swap their connection to the coil every half turn, just as the coil's voltage reverses. The output therefore always pushes in the same direction. It is bumpy, rising and falling with each half turn, but it never reverses. With many coils and many commutator segments, the bumps overlap and the output becomes nearly smooth direct current. Generators of this kind, called dynamos in the strict sense, powered the first electric lighting systems and the direct-current networks of the late nineteenth century.

Commutators have drawbacks. The brushes spark as they cross between segments, the copper and carbon wear, and the arrangement becomes harder to manage as voltages and currents rise. Today, when direct current is needed from a rotating machine, engineers almost always generate alternating current and convert it with semiconductor rectifiers. The commutator survives mainly in small motors.

## The Car Alternator: A Middle-Sized Example

The alternator under the hood of a car is worth a close look because it combines most of the ideas involved. It is driven by a belt from the engine and must supply the car's electrical system and recharge its battery, at engine speeds ranging from idle to several thousand revolutions a minute.

Inside, the rotating part is not a permanent magnet but an electromagnet: a coil wound on the shaft, enclosed between two iron pieces with interlocking fingers that form alternating north and south poles around the circumference. A small direct current reaches this rotating coil through a pair of slip rings. Because this current only creates the magnetic field and is much smaller than the output, the slip rings and brushes carry little load and last a long time.

The stationary part, the stator, carries three separate sets of windings spaced around the housing. As the rotor turns, each set produces an alternating voltage, each one reaching its peak a third of a cycle after the one before. A bridge of diodes inside the alternator housing converts these three overlapping waves into direct current for the battery. Because three phases overlap, the rectified output is much smoother than a single phase would give.

The clever part is regulation. Engine speed varies constantly, and if the magnetic field were fixed, the output voltage would rise and fall with it. Instead, a voltage regulator measures the system voltage and adjusts the current in the rotor coil, weakening the magnetic field when the alternator spins fast and strengthening it when it spins slowly. The output stays close to the level the battery needs. This control over the field strength is something the bicycle dynamo's permanent magnet cannot offer, which is why its lamp brightens and dims with your speed.

## The Power Station Generator

At a large thermal power station, the generator is a long horizontal cylinder coupled to the end of a steam or gas turbine. Its architecture is the car alternator's, scaled up enormously and refined for efficiency. A rotor carrying field windings spins inside a stator carrying three-phase windings. Direct current for the rotor's field comes from an excitation system, either through slip rings or from a small generator mounted on the same shaft whose output is rectified by electronics that rotate along with it, avoiding brushes altogether.

There is one crucial difference. A car alternator's output is rectified, so its frequency does not matter. A grid generator delivers alternating current directly to the network, and every generator on that network must produce exactly the same frequency, in step with all the others. The frequency of the voltage is fixed by the rotor's speed and the number of magnetic poles it carries. A rotor with one north and one south pole produces one cycle per revolution, so on a fifty-cycle grid it must turn at three thousand revolutions per minute, and on a sixty-cycle grid at thirty-six hundred. This is why large steam turbine generators spin at those speeds, and why their rotors are long and slender, to keep the enormous forces at the rim within what steel can bear.

Hydroelectric generators work differently because water turbines turn slowly. To produce the same frequency at a much lower speed, their rotors carry many pairs of poles arranged around a wide wheel. A large hydroelectric generator looks less like a cylinder than a giant flat drum, sometimes many meters across, turning at perhaps a hundred or a couple of hundred revolutions per minute.

A grid generator is locked to the network by magnetic forces. If the turbine pushes harder, the rotor does not speed up; instead it advances slightly ahead of the position it would otherwise occupy relative to the rotating field in the stator, and the generator delivers more power to the grid. The machine is called a synchronous generator for this reason. If the turbine pushes too hard, or the grid is disturbed violently, the rotor can lose step entirely, a serious event that protection systems are designed to detect and halt quickly.

Large generators produce so much heat from the currents in their windings that cooling is a central design problem. Many of the largest are filled with hydrogen gas rather than air, because hydrogen carries heat away more effectively and creates less drag on the spinning rotor. Some pass water directly through hollow copper conductors in the stator windings. Losses are a small percentage of the output, but in a machine of this size even a small percentage is a great deal of heat.

## Why Three Phases

Nearly every generator larger than a bicycle dynamo produces three-phase power, and the reason goes beyond convenience. A single-phase generator delivers power in pulses, peaking twice each cycle and falling to zero in between. That pulsation reaches back through the shaft as a vibrating torque. With three phases spaced a third of a cycle apart, the total power delivered is constant from moment to moment, so the torque on the shaft is smooth.

Three-phase transmission is also economical with metal. Three wires can carry the power of three separate single-phase circuits, which would otherwise need six, because the return currents of balanced phases cancel each other. And three-phase supply produces a rotating magnetic field in a motor's stator without any extra components, making it the natural partner of the induction motors that run most of industry.

Newer generators do not always follow the classic pattern. Many wind turbines use permanent-magnet generators whose output varies in frequency with wind speed, and power electronics convert the variable output into steady grid frequency. Solar panels do not rotate at all and use inverters to produce alternating current electronically. But the great majority of the world's electricity still comes from magnets turning past coils, by the same principle that makes a bicycle lamp glow brighter as the rider picks up speed.

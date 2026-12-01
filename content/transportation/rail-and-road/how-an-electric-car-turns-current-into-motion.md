# How an Electric Car Turns Current into Motion

Press the accelerator of an electric car from a standstill and the first thing you notice is what is missing. There is no rising engine note, no pause while a gearbox decides what to do, no shudder as a clutch engages. The car simply moves, smoothly and immediately, with a faint whine from somewhere underneath. That impression of simplicity is accurate in one sense: an electric drivetrain has far fewer moving parts than a petrol or diesel one. But between the battery and the wheels sits a chain of components doing quite sophisticated work, converting stored chemical energy into precisely controlled rotating magnetic fields, thousands of times per second.

Following the energy from the battery to the road is the clearest way to see how it all fits together.

## The Battery Pack

An electric car's battery is not one battery but thousands, or at least hundreds, of individual lithium-ion cells wired together. Each cell produces a modest voltage, a few volts, so cells are connected in series to build up a pack voltage of several hundred volts, and in parallel to increase capacity and the current the pack can deliver. Cells come in several physical formats, small cylindrical cans similar to but larger than household batteries, flat rectangular pouches, and rigid prismatic cases, and manufacturers have strong and differing views about which works best.

Cells are usually grouped into modules, and modules into a pack, which typically forms a large flat slab under the floor of the car. Placing the heaviest component there lowers the centre of gravity and helps handling, and the pack's rigid structure can contribute to the strength of the body. Some newer designs dispense with modules and build cells directly into the pack structure to save weight and space.

Watching over the cells is the battery management system, a set of electronics that monitors the voltage and temperature of each cell or group of cells. Lithium-ion cells are sensitive. They degrade if charged too full or discharged too empty, if they get too hot, or if charged quickly when cold. In the worst case, a damaged or overheated cell can enter thermal runaway, a self-sustaining reaction that releases heat and gases and can spread to neighbouring cells. The management system prevents these conditions by limiting charging and discharging power, balancing the charge between cells so that none is pushed beyond its limits, and controlling the pack's cooling and heating. Most modern packs are liquid-cooled, with coolant flowing through plates or channels in contact with the cells, because keeping cells in a comfortable temperature range is essential both for performance and for long life.

## The Inverter

The battery supplies direct current, steady and one-directional. Most modern electric car motors run on alternating current, specifically three-phase AC, in which three currents rise and fall in sequence, each offset from the others by a third of a cycle. Converting the battery's DC into precisely controlled three-phase AC is the job of the inverter.

An inverter does this by switching. It contains power semiconductors, transistors capable of handling hundreds of amps, arranged so that each of the motor's three phase windings can be connected rapidly to either the positive or negative side of the battery. By switching each transistor on and off thousands of times per second, and varying the fraction of time it spends on, the inverter can synthesise a smooth, sinusoidal current in each winding. This technique is called pulse-width modulation. The frequency of the synthesised AC sets the motor's speed, and its amplitude, along with its timing relative to the rotor's position, sets the torque.

The inverter is where much of the cleverness of an electric drivetrain lives. Its control software, running on a dedicated processor, constantly measures currents and rotor position and adjusts the switching pattern to deliver exactly the torque the driver is requesting. Inverters also generate heat through switching losses and must be cooled. A significant recent advance has been the shift from silicon transistors to ones made of silicon carbide, a material that can switch faster and at higher voltages with lower losses, which improves efficiency and extends range.

## The Motor

The motor turns electrical energy into mechanical rotation using the forces between magnetic fields. The stationary part, the stator, contains copper windings that carry the three-phase currents from the inverter. Together, these currents produce a magnetic field that rotates around the inside of the stator. The rotating part, the rotor, is pulled around by that field.

Two main kinds of motor dominate electric cars. In a permanent-magnet synchronous motor, the rotor contains powerful permanent magnets, usually made with rare-earth elements such as neodymium. The magnets lock onto the rotating field and turn in step with it. These motors are compact, powerful, and highly efficient, which is why they are the most common choice. Their disadvantages are the cost and supply concerns surrounding rare-earth materials, and some losses at high speed caused by the magnets themselves.

In an induction motor, the rotor has no magnets at all, only a cage of conducting bars. The rotating field induces currents in those bars, which create their own magnetic field that the stator's field then drags around. The rotor always turns slightly slower than the field, because that difference, the slip, is what induces the currents. Induction motors are rugged, cheap, and avoid rare earths, and they have very low losses when unpowered, which makes them attractive as a second motor in a dual-motor car that is only engaged when extra power is needed. Some manufacturers use both types in the same vehicle for that reason.

Other designs exist, including motors that use wound rotors instead of permanent magnets and reluctance motors that rely on the rotor's shape, and engineers continue to explore ways to reduce or eliminate rare-earth content.

## Torque from Standstill, and the Single Gear

An electric motor can produce its full torque from zero speed. A petrol engine, by contrast, produces little torque at very low speeds and must be kept spinning within a fairly narrow range to work well, which is why it needs a multi-speed gearbox and a clutch or torque converter to get a car moving from rest. The electric motor needs none of this. It delivers strong torque the instant it is asked to, which gives electric cars their characteristic brisk acceleration from a standstill.

Electric motors can also spin very fast, often well over ten thousand revolutions per minute. This wide operating range means most electric cars need only a single fixed reduction gear between motor and wheels, along with a differential. At higher speeds, the motor's torque falls off, because the voltage it generates as it spins begins to oppose the battery voltage. The inverter manages this by a technique called field weakening, which lets the motor keep producing power at high speeds at the cost of some efficiency. A handful of high-performance electric cars use a two-speed gearbox to improve both acceleration and top-speed efficiency, but for most, a single gear is enough.

## Regenerative Braking

Because the motor is an electrical machine, it can also run in reverse as a generator. When the driver lifts off the accelerator or presses the brake, the inverter changes its switching so that the motor resists the rotation of the wheels and pushes current back into the battery. This regenerative braking slows the car while recovering some of the energy that would otherwise be lost as heat in the brake discs.

How much energy can be recovered depends on the driving. In stop-and-go city traffic, regenerative braking makes a big difference, and it is a large part of why electric cars are relatively efficient in towns. On a steady motorway cruise, there is little braking and so little to recover. Many electric cars offer a one-pedal driving mode in which lifting off the accelerator produces strong regenerative braking, so the friction brakes are only needed for emergencies or final stops. Friction brakes in electric cars often wear very slowly as a result, and some owners find their brake discs rusting through lack of use.

## Charging and the High-Voltage Architecture

Charging is the drivetrain running in a different direction. Mains electricity is alternating current, so slower home and workplace charging uses an onboard charger to convert AC to DC for the battery. Faster public chargers convert the power to DC themselves, in large roadside cabinets, and feed it directly to the battery, bypassing the onboard charger. The charging rate is limited mainly by the battery's ability to accept current without damage, which depends on its chemistry, temperature, and state of charge. Charging slows as the battery fills, which is why the first part of a fast charge is much quicker than the last.

Most electric cars have used battery voltages around four hundred volts. Some newer models use roughly eight hundred volts, an architecture introduced to production cars by the Porsche Taycan and adopted by several other makers. Higher voltage means lower current for the same power, which reduces resistive heating in cables and allows faster charging with lighter wiring.

Put together, the drivetrain of an electric car converts a very high fraction of the energy in its battery into motion at the wheels, far more than an internal combustion engine manages with its fuel. The difference shows up as heat that is not produced, noise that is not made, and parts that are not there.

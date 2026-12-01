# Fly-by-Wire and the Computer Between Pilot and Wing

In the cockpit of many modern airliners, the pilot's hand rests not on a control wheel but on a small sidestick at the outer edge of the seat, rather like a games controller mounted on an armrest. Move it a little to the right and the aircraft banks. But nothing connects the stick to the ailerons on the wing except wires carrying electrical signals, and between those wires sits a set of computers deciding what the pilot's movement means. The stick does not command the surfaces directly. It asks for an outcome — a roll rate, a change in pitch — and the computers work out how to deliver it. This arrangement is called fly-by-wire, and it has quietly changed what it means to fly an airplane.

## From Cables to Hydraulics to Wires

In the earliest aircraft, and in most small private planes today, the pilot's controls connect to the control surfaces through cables, pulleys, and pushrods. Pull back on the yoke and a cable runs back through the fuselage to the elevator on the tail and tilts it up. The pilot feels the air pressing on the surfaces through the controls, which gives a direct, intuitive sense of how fast the aircraft is going and how hard it is being pushed.

As aircraft grew larger and faster, the forces needed to move their control surfaces outgrew human muscle. Designers added hydraulic boosters, and eventually fully powered controls in which the pilot's inputs move valves that send high-pressure fluid to actuators at each surface. The pilot no longer felt the real air loads, so artificial feel systems — springs, weights, and devices that stiffened the controls as speed increased — were added to give back some of that sensation. The mechanical path from cockpit to tail remained, but it now commanded hydraulics rather than surfaces directly.

Fly-by-wire removes the remaining mechanical link. The pilot's inputs are measured by sensors and converted into electrical signals. Flight control computers read those signals along with data from a large number of other sensors — air data probes measuring speed and altitude, inertial units measuring rotation and acceleration, angle-of-attack vanes, position sensors on every surface — and then send commands to the actuators. The hydraulics are still there, doing the heavy work, but the decision about how far and how fast to move each surface is made in software.

## Why Go to the Trouble

The first and most obvious gain is weight and simplicity of installation. Wires are lighter than long runs of cables and rods, and they do not need to be routed in straight lines with pulleys at every bend. But weight is not the main reason fly-by-wire spread.

The more important benefit is that once a computer sits in the loop, the designer can shape how the aircraft responds. A conventional airplane's handling is fixed by its aerodynamics; if it tends to pitch up as it slows, or to wallow in turbulence, the pilot has to correct for that. With fly-by-wire, the computers can make the aircraft behave the same way across a wide range of speeds, weights, and center-of-gravity positions. They can damp out the gentle oscillations that every airplane has, smooth the response to gusts, and make the aircraft feel solid and predictable.

Military aircraft took this further. A fighter designed to be naturally unstable can be more agile, because it is always on the edge of departing from straight flight and can be tipped into a maneuver with little effort. No human could fly such an aircraft unaided; the corrections needed are too fast and too continuous. With a computer making many adjustments every second, the instability becomes an asset. Several generations of combat aircraft have been built this way, and their nimbleness depends entirely on the flight control computers never stopping their work.

Fly-by-wire also enables what is called envelope protection. Every aircraft has limits: a minimum speed below which the wing stalls, a maximum speed beyond which the structure or control surfaces are at risk, a maximum load factor that the airframe is built to withstand, a maximum bank angle beyond which it should not normally be rolled. In a conventional aircraft, staying within these limits is the pilot's job. In a fly-by-wire aircraft with envelope protection, the computers can refuse to let the aircraft exceed them, or at least resist strongly. A pilot who hauls the stick fully back in an emergency, trying to climb away from terrain, can get the maximum performance the wing can safely give without stalling it, because the computer holds the angle of attack just below the stall.

## Different Philosophies

Not every manufacturer has approached fly-by-wire the same way, and the differences say something about how engineers think about the relationship between pilot and machine.

Airbus, which introduced fly-by-wire to the civil market with the A320 in the late 1980s, built its systems around a sidestick and strong envelope protection. In its normal mode, the aircraft will not allow the pilot to exceed the protected limits regardless of stick input. The two sidesticks, one for each pilot, are not mechanically linked, so one pilot cannot feel what the other is doing through the controls. The thrust levers, while autothrust is engaged, do not move by themselves to reflect the engines' commanded thrust. All of this follows from a view that the aircraft should protect itself and that the cockpit should be clean and uncluttered.

Boeing, when it adopted fly-by-wire on the 777 in the 1990s, kept a conventional control column and made its envelope protection softer: the aircraft pushes back with increasing force as the pilot approaches a limit, but a determined pilot can override it. The two control columns remain linked, and the thrust levers move when the autothrottle moves the engines. The intent was to keep the pilot in clear, physical authority and to make the fly-by-wire aircraft feel familiar to people trained on earlier Boeings.

Both approaches have their defenders, and both have excellent safety records. The debate between them is less about which is right than about which kinds of mistakes each design makes easier or harder.

## When the Computers Lose Confidence

The great strength of fly-by-wire — that software interprets every input — is also its central vulnerability. The computers can only be as good as the information they receive, and as good as their programming for situations the designers did not foresee.

To protect against failures, fly-by-wire systems are built with deep redundancy. There are typically several flight control computers, sometimes of different designs from different suppliers, running software written by separate teams, so that a single programming error is unlikely to affect all of them. Sensors are duplicated or triplicated, and the computers compare them, voting out any that disagree with the others. Electrical and hydraulic power come from multiple independent sources.

When sensor data becomes unreliable or certain failures occur, the systems degrade in stages. Protections drop away first, then some of the automatic stabilization, until in the most severe cases the aircraft falls back to a mode where pilot inputs move the surfaces more directly, with little or no help. These degraded modes are where much of the hard training happens, because a pilot who has spent years flying an aircraft that protects itself must suddenly fly one that does not, often in a confusing situation with alarms sounding.

Accident investigations over the years have repeatedly highlighted this transition. Blocked or iced speed probes feeding inconsistent data to the computers, a single faulty sensor driving an automated system to act on false information, crews uncertain which mode the aircraft was in or what it would do next: each case has led to changes in design, training, and the way information is presented in the cockpit. The lesson that recurs is not that automation is dangerous but that people must understand what the automation is doing, and must be able to tell when it has stopped doing it.

## The Airplane as a Negotiation

Fly-by-wire has moved most new airliners, and many business jets and military aircraft, onto a footing where the pilot's role is closer to that of a supervisor issuing intentions than a hand on the cable. Some of the most recent designs add further layers: active control of wing loads in gusts to allow lighter structures, automatic protection against flying into terrain, and control laws that adapt to damage.

What remains constant is the negotiation at the heart of it. The designers decide, years before any particular flight, how much authority to give the pilot and how much to the software, and what each should do when they disagree. The person in the seat inherits those decisions, mostly without thinking about them, through a stick that weighs almost nothing and moves only a few degrees in each direction. On an ordinary day the arrangement is invisible. On the rare bad day, the quality of those early decisions becomes the most important thing in the aircraft.

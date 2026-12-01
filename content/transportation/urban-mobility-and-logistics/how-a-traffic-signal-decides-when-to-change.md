# How a Traffic Signal Decides When to Change

Sit at a red light at two in the morning, the only car at an empty intersection, and it is hard not to wonder what the signal is waiting for. Sometimes it changes almost instantly, as if it noticed you. Sometimes it seems to ignore you for an eternity. The behavior is not random. Each signal runs a program, sometimes simple and sometimes remarkably sophisticated, and the way it decides when to turn green depends on what it can sense, how it has been told to prioritize, and whether it is talking to its neighbors.

Following that program step by step reveals a small world of engineering that most drivers, cyclists, and pedestrians never think about, even though they interact with it dozens of times a day.

## The Cabinet on the Corner

Every signalized intersection has a controller, typically housed in a metal cabinet on one of the corners. Inside are the electronics that decide which lights to show, a power supply, a backup system on some, communication equipment linking the intersection to a central system, and a conflict monitor. The conflict monitor is a crucial safety device. It continuously watches the outputs, and if it ever detects that conflicting movements, say north-south and east-west, are both being shown green, it immediately puts the intersection into flashing mode. The controller can malfunction; the monitor exists so that a malfunction never produces a deadly combination.

The controller thinks in terms of phases. A phase is a set of movements that can safely proceed at the same time. A simple intersection of two streets might have just two phases: north-south through traffic, then east-west. A busier intersection adds protected left-turn phases, during which turning vehicles get a green arrow while opposing traffic waits. Pedestrian crossings are typically tied to the vehicle phases running parallel to them. The sequence of phases, and how long each one lasts, is what the signal program defines.

Between greens, the signal shows yellow and then often a short all-red interval, during which every direction sees red. The yellow is timed based on approach speed, giving a driver who is too close to stop comfortably enough time to proceed through. The all-red gives vehicles that entered on the last moment of yellow time to clear the intersection before cross traffic starts. Engineers calculate these intervals from formulas that account for reaction time, deceleration rates, and the width of the intersection.

## Fixed Time Versus Actuated

The simplest signals run on fixed time. Each phase lasts a set number of seconds, and the cycle repeats endlessly. Fixed-time signals are predictable and work well in dense downtown grids where traffic is heavy and consistent and where coordinating many intersections matters more than responding to individual cars. Many signals run different fixed-time plans at different times of day: one for the morning peak, one for midday, one for the evening, one for overnight.

Most signals outside dense downtowns are actuated, meaning they respond to detected demand. The classic detector is the inductive loop, a coil of wire cut into the pavement near the stop line, whose shape is often visible as a rectangle or diamond of sealed saw cuts. An alternating current runs through the loop, creating a magnetic field. When a large metal object such as a car stops above it, the inductance of the loop changes, and the detector registers a vehicle. Some bicycles, especially those with little metal, are hard for loops to detect, which is why some cities mark the sweet spot on the pavement where a cyclist should stop to be noticed.

Newer installations often use video detection, with cameras mounted on the signal poles, or radar sensors, which can detect vehicles in a zone and sometimes measure their speed and distance. Pedestrians are usually detected by push buttons, which in many places do nothing more than tell the controller to include a pedestrian walk interval in the next cycle.

An actuated controller uses these inputs to decide how long to hold each green. A phase has a minimum green, long enough for stopped vehicles to start moving. As long as vehicles keep arriving over the detectors, the controller extends the green a little at a time. When a gap appears in the traffic, longer than a set threshold, the controller concludes the queue has cleared and moves to the next phase that has a waiting call. If vehicles keep arriving without a gap, the green eventually hits a maximum limit, so that cross traffic is not starved forever.

That explains the two-in-the-morning experience. If the signal is actuated and you are the only car, it should change soon after you arrive, since there is no competing demand. If it ignores you, it may be running a fixed-time plan, or the detector may have failed to sense your vehicle, or it may be in a coordinated mode that holds the main street green regardless.

## Coordination and the Green Wave

An isolated signal optimizes only itself. But intersections along a corridor affect one another. If each signal turns green independently, a platoon of cars released from one light may arrive at the next just as it turns red, and the corridor becomes a series of stops.

Coordination solves this by timing signals relative to one another. All signals in a coordinated group share a common cycle length, the total time to run through all phases once. Each signal is assigned an offset, the delay between a reference point in the master cycle and the start of its own green on the main street. Set the offsets correctly, and a platoon traveling at the design speed will reach each signal just as it turns green, a green wave. Traffic engineers have long drawn time-space diagrams, with distance along the corridor on one axis and time on the other, to visualize these waves and choose offsets.

On one-way streets, a green wave is relatively easy to achieve, which is one reason many downtown grids were converted to one-way operation in the mid-twentieth century. On two-way streets, setting offsets that favor both directions at once is harder and depends on the spacing between intersections. Engineers often accept a compromise, or favor the peak direction at different times of day.

Coordination can be set for any speed. Some cities have experimented with green waves timed for cyclists, so that someone riding at a moderate pace hits a sequence of greens, as Copenhagen has done on some major bike routes.

## Adaptive Systems

Fixed timing plans, even good ones, go stale as traffic patterns change, and retiming them requires engineers to collect new counts and recalculate. Adaptive traffic control systems attempt to adjust timing continuously in response to measured conditions.

Two well-known adaptive systems developed in the 1970s and 1980s are SCOOT, developed in Britain, and SCATS, developed in Sydney, Australia. Both use detectors at many intersections to measure traffic flows and adjust cycle lengths, phase durations, and offsets, though they differ in method. SCOOT builds a model of traffic flow along each link and makes frequent small adjustments, while SCATS works more from measurements at the stop line and selects among plans and adjustments based on degrees of saturation. Both have been deployed in many cities worldwide, and newer systems continue to refine the approach using better sensors and data.

Adaptive control tends to deliver its biggest benefits where traffic is variable and unpredictable, such as near stadiums, shopping districts, or on corridors affected by incidents. Where traffic is consistently heavy and predictable, a well-designed fixed-time plan can perform nearly as well.

## Priority for Buses, Trains, and Emergencies

Signals can also be told to favor particular vehicles. Transit signal priority detects an approaching bus or tram, by radio, GPS, or a dedicated detector, and adjusts timing to help it through, either by extending a green that is about to end or by shortening a red. Unlike a full preemption, priority does not abruptly interrupt the normal cycle; it nudges it, and the controller recovers to normal timing afterward.

Emergency vehicle preemption goes further. When an ambulance or fire engine approaches, the signal transitions safely through yellow and all-red to give the emergency vehicle a green, holding cross traffic until it passes. Railroad preemption, at intersections near level crossings, ensures that cars are cleared off the tracks before a train arrives.

## Signals and Pedestrians

Signals have historically been designed mostly around cars, and pedestrians have sometimes been treated as an afterthought. Walk intervals are timed based on an assumed walking speed, and engineering standards in several countries have been revised to use slower assumed speeds that better reflect older adults and people with disabilities. Accessible pedestrian signals add audible tones, speech messages, and vibrating buttons for people who are blind or have low vision.

A frequent complaint is the beg button, a push button that must be pressed for the walk signal to appear at all, even in busy pedestrian areas. Some cities have programmed signals in busy districts to include the walk phase automatically on every cycle, reserving push buttons for places where foot traffic is sparse. A leading pedestrian interval, giving walkers a few seconds' head start before cars, is another change a controller can implement with nothing more than new programming.

The red light at two in the morning, then, is not indifference. It is a program, written by an engineer, balancing safety intervals, detector inputs, coordination with neighbors, and priorities for buses and fire trucks, executing the same logic it will run again in a minute and a half for whoever comes next.

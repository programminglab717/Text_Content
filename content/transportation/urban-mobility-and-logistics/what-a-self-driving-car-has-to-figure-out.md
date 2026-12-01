# What a Self-Driving Car Has to Figure Out

A car without a driver pulls up to a four-way stop in a residential neighborhood. Another car has arrived at the cross street at nearly the same moment. A cyclist is approaching from behind on the right. On the far corner, a child holding a ball stands at the edge of the sidewalk, looking toward the street. A human driver would take in this scene in a fraction of a second and probably not think about it consciously: make eye contact with the other driver, wave them through or go, keep an eye on the child, let the cyclist pass. For a machine, every element of that judgment has to be constructed from sensor data and software, and doing it reliably, millions of times, is one of the hardest engineering problems of the age.

Self-driving cars, or more formally automated vehicles, have moved from science fiction to research prototypes to commercial robotaxi services operating in a number of cities. Understanding how they work means breaking the driving task into its component parts, each of which turns out to be harder than it looks.

## Levels and Domains

It helps to start with vocabulary. The engineering society SAE International publishes a widely used classification of driving automation into six levels, from zero to five. At the lower levels, the system assists a human driver who remains responsible: adaptive cruise control, lane keeping, and combinations of the two that steer and manage speed on highways while the driver watches. At Level 3, the system drives in certain conditions and the human may disengage but must be ready to take over when asked. At Level 4, the system drives entirely on its own within a defined set of conditions and needs no human fallback; if something goes wrong, it must bring itself to a safe stop. Level 5 would drive anywhere a human could, under any conditions, and no such system exists.

The key phrase in Level 4 is the operational design domain: the specific conditions in which the system is designed to work. A robotaxi might be designed for a particular set of city streets, at certain speeds, in certain weather, during certain hours. Outside that domain, it does not operate. The commercial driverless services running today are Level 4 systems with carefully bounded domains, which is why they launch city by city and often expand their service areas gradually.

## Sensing the World

The first task is perception: building a picture of the surroundings. Most automated vehicles carry a suite of complementary sensors.

Cameras provide rich visual information, including color, which is essential for reading traffic lights, signs, and lane markings, and for recognizing objects. They are cheap and high-resolution, but they do not directly measure distance, and they struggle in glare, darkness, and poor weather.

Lidar, which stands for light detection and ranging, fires laser pulses and measures the time they take to reflect back, building a three-dimensional point cloud of the surroundings with precise distances. The spinning units on the roofs of early prototype vehicles were lidar. Lidar works in darkness and provides excellent geometry, but it has historically been expensive and can be degraded by heavy rain, snow, or fog.

Radar uses radio waves to detect objects and measure their speed directly through the Doppler effect. It works well in bad weather and at long range, but its resolution is lower than that of lidar or cameras.

Different companies weigh these sensors differently. Some build systems around all three, relying on their complementary strengths and on redundancy; others have pursued approaches that rely primarily on cameras, arguing that humans drive with vision alone and that cameras plus powerful software can do the same. This remains one of the field's most prominent technical debates.

Raw sensor data is not understanding. Software, much of it based on machine learning models trained on vast amounts of labeled driving data, must segment the data into objects, classify them as cars, trucks, pedestrians, cyclists, traffic cones, and so on, estimate their positions and velocities, and track them over time. It must also determine the vehicle's own position precisely, typically by matching sensor readings against detailed prebuilt maps that record lane geometry, curbs, signs, and signals down to a few centimeters.

## Predicting What Others Will Do

Knowing where things are is not enough. A safe driver must anticipate where they will be. The second task is prediction: estimating the likely future trajectories of every relevant road user.

This is where driving becomes a social problem. A car in the next lane with its turn signal on will probably change lanes, but it might not. A pedestrian looking at a phone near a crosswalk might step out. The child with the ball at the corner might chase it into the street. Prediction systems generate probabilities over multiple possible futures for each actor, informed by their current motion, the road layout, traffic rules, and learned patterns of behavior. They must also account for the fact that other road users respond to the automated vehicle itself, so that its own actions influence what others will do.

Humans handle much of this through subtle cues: eye contact, a slight change in posture, the way a car creeps forward at a stop sign. Machines must learn to read the cues that can be sensed, and to behave conservatively when intentions are ambiguous. Too conservative, and the vehicle becomes a hazard of a different kind, hesitating at intersections, stopping unexpectedly, frustrating the drivers around it and blocking traffic.

## Planning and Control

The third task is planning: choosing what to do. Given the map, the current scene, and predictions about everyone else, the planner selects a path and speed profile that make progress toward the destination while keeping safe margins, obeying traffic rules, and riding smoothly. Planning happens at several time scales at once: the route through the city, the next maneuver such as a lane change or turn, and the precise trajectory for the next few seconds, recomputed many times per second.

Finally, the control system translates the planned trajectory into commands for steering, throttle, and brakes, compensating for the vehicle's dynamics and for road conditions.

## The Long Tail

The fundamental difficulty in automated driving is not the common case. Driving down a clear road, following lanes, stopping at red lights, keeping distance from the car ahead: these are largely solved problems. The difficulty lies in the long tail of rare situations. A police officer directing traffic with hand signals that contradict the signal lights. A mattress lying in a highway lane. A construction zone where cones redirect traffic onto the wrong side of the road. A flock of birds, a plastic bag blowing across the road, a person in a costume, a truck carrying a picture of a stop sign. Each situation is uncommon, but there are effectively unlimited numbers of them, and together they occur often.

Developers address the long tail through enormous amounts of data, including miles driven on public roads and far more in simulation, where rare scenarios can be generated and replayed with variations. They also rely on remote assistance: human operators in a control center who can be consulted when a vehicle is confused, not to drive it with a joystick in most systems, but to give it guidance, such as confirming that it may proceed around an obstacle.

## Robotaxis on the Street

The modern history of the field is often traced to a series of competitions run by the U.S. Defense Advanced Research Projects Agency. In the first Grand Challenge, in 2004, no vehicle completed the desert course. In the second, in 2005, several did, with a Stanford University team winning. The 2007 Urban Challenge moved the contest to a simulated urban environment with traffic. Many engineers who competed went on to lead the industry's major programs.

By the late 2010s and early 2020s, several companies were testing automated vehicles in cities, and a few began offering rides to the public with no one in the driver's seat. Waymo, which grew out of Google's self-driving project, launched fully driverless rides in the Phoenix area and later expanded to San Francisco, Los Angeles, and other cities. Chinese companies launched robotaxi services in several Chinese cities. The path has been uneven; one prominent operator, Cruise, had its permit to run driverless vehicles in California suspended in 2023 after one of its cars dragged a pedestrian who had been thrown into its path by another vehicle, and its parent company later ended the robotaxi effort.

## What It Might Mean for Cities

How automated vehicles will change cities is genuinely uncertain. If they make car travel cheaper and more pleasant, people may travel more by car, adding to traffic, much as ride-hailing did. Empty vehicles cruising between passengers or circling instead of parking could add further congestion. On the other hand, shared automated vehicles could reduce the need for private car ownership and parking, and automated shuttles might extend transit into areas where conventional buses are too expensive to run. Safety benefits could be large if automated systems prove substantially safer than human drivers, who cause the overwhelming majority of crashes through distraction, impairment, fatigue, and error. Whether those benefits materialize at scale depends not only on engineering but on pricing, regulation, and the choices cities make about their streets.

At the four-way stop, the automated car has waited a beat, inched forward to signal its intent, seen the other car hold back, and proceeded slowly, its sensors still tracking the child on the corner, who has not moved. It is a small act. Getting it right, every time, everywhere, is the whole challenge.

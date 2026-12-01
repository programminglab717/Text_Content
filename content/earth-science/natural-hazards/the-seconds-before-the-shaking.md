# The Seconds Before the Shaking

In Mexico City, the earthquake siren has a sound people recognize instantly: a looping, urgent electronic wail broadcast from loudspeakers on poles across the city, followed by a recorded voice announcing a seismic alert. When it sounds, people walk out of office buildings, leave apartments, and gather in streets and plazas. On a good day, they have most of a minute before the ground begins to move. The earthquake has already happened, hundreds of kilometers away on the Pacific coast. What the siren announces is that its waves are on their way.

Earthquake early warning is often misunderstood as earthquake prediction. It is nothing of the kind. No one can say when the next large earthquake will strike. What early warning systems do is detect an earthquake that has just begun, figure out within seconds how big it is and where, and race the news ahead of the seismic waves to places that have not yet started shaking. The margin is small, from a few seconds to perhaps a minute. Walking through how a system works, step by step, shows both why those seconds are achievable and why they are so hard to stretch.

## Step One: The Race Between Light and Rock

The whole idea depends on a speed difference. Seismic waves travel through the crust at a few kilometers per second. The fastest, the compressional P waves, carry relatively little energy and cause mostly a sharp jolt. The slower shear and surface waves that follow carry the strong shaking that damages buildings. Electronic signals, by contrast, travel through cables and radio links at nearly the speed of light, effectively instantaneously on the scale of a region.

So if a seismometer near the fault detects the first P waves, and that information can be processed and broadcast quickly enough, the alert can reach a city farther away before the damaging waves do. The farther the city from the epicenter, the longer the warning. Mexico City benefits from geography: many of the large earthquakes that threaten it occur along the subduction zone off the Pacific coast, far enough away that the alert can arrive well ahead of the shaking. That is why Mexico built one of the earliest public warning systems, with sensors along the coast, after the devastating 1985 earthquake.

## Step Two: Deciding Fast

The hard part is the computation. A system cannot wait for the earthquake to finish, or even for the strong shaking to arrive at nearby stations, because by then the warning time is gone. It must decide from the first few seconds of P-wave data at a handful of stations.

The first task is location. When several stations detect P waves, the differences in arrival times allow the system to triangulate the epicenter, much as one can locate a lightning strike by comparing when thunder arrives at different places. The second task is size. Algorithms estimate magnitude from features of the earliest waveforms, such as how large the initial P-wave motions are and how much energy they carry at different frequencies. Larger earthquakes tend to produce larger, lower-frequency initial motions, though the relationship is imperfect.

From the estimated location and magnitude, the system then predicts how strongly the ground will shake at each place in the region, using models of how shaking decays with distance. It compares those predictions against thresholds set in advance, decides who should be alerted, and sends the message. In well-designed systems, this entire chain, from first detection to alert, takes only a few seconds.

As more stations report and more data accumulate, the estimates are updated continuously. An alert may be revised upward as an earthquake proves larger than first thought, and the alert area expanded.

## Step Three: The Problem of Big Earthquakes

The largest earthquakes pose a peculiar difficulty. A great subduction earthquake may rupture a fault hundreds of kilometers long over a period of minutes. In the first few seconds, when the system must make its call, only a small part of that rupture has happened. The early P waves look much like those of a moderate earthquake, because at that moment, that is what the earthquake still is. Algorithms that estimate magnitude from early data tend to underestimate the very largest events, a problem known as magnitude saturation.

The 2011 Tohoku earthquake off northeastern Japan demonstrated this. Japan's nationwide warning system, which had been issuing public alerts since 2007, detected the earthquake quickly and sent warnings before strong shaking reached many areas. But its initial magnitude estimate fell well short of the event's eventual size, and so the alert area was smaller than the region that ultimately experienced strong shaking. Tokyo, far to the south of the epicenter, did not initially receive an alert, although it shook strongly.

The response has been to add methods that do not depend solely on the first seconds of the P wave. Some algorithms track the rupture as it grows, estimating the extent of the slipping fault in real time. Others use high-rate satellite positioning data, which can measure the large permanent ground displacements of a great earthquake directly without saturating. Still others skip the magnitude estimate altogether and simply propagate observed strong shaking forward: if stations in one area are shaking hard, places just beyond them are alerted that the same shaking is coming.

## Step Four: The Blind Zone

There is one place early warning can never help much: near the epicenter. It takes time for the P wave to reach the first stations, a few more seconds to process the data, and more to deliver the alert. By then, the shear waves have already travelled some distance outward. Inside that radius, the alert arrives after the shaking has begun, or not at all. This region is called the blind zone, and for a typical system it may extend a few tens of kilometers from the epicenter.

The blind zone is often where shaking is strongest. It means early warning offers the most protection to places at moderate distances from the fault, where shaking is still damaging but there is time to react. Dense networks of sensors placed close to the faults, faster processing, and quicker delivery shrink the blind zone, but physics guarantees that it never disappears.

A painful illustration came in Mexico in September 2017, when a powerful earthquake struck not on the distant coast but beneath the central part of the country, much closer to the capital. Coincidentally, it occurred on the anniversary of the 1985 disaster, only hours after a national earthquake drill. For many places, the shaking arrived nearly simultaneously with the alert, or before it, because the source was so close. Buildings collapsed in Mexico City and in towns nearer the epicenter.

## Step Five: The Last Link

An alert is only useful if it reaches people and machines in time, and if they know what to do with the seconds they get.

Delivery is a technical challenge. Sirens, radio and television broadcasts, dedicated receivers in schools and businesses, and mobile phone alerts each have different speeds and reach. Mobile networks were not designed to push a message to millions of phones within a second or two, and some delivery methods are too slow for nearby areas. Systems such as ShakeAlert on the west coast of the United States have worked with phone makers, wireless carriers, and app developers to shave down delivery times.

Automated responses can act faster than people. Japan's high-speed trains are connected to seismic detection systems that cut power and apply the brakes automatically when an earthquake is detected, reducing speed before the strongest shaking arrives. Elevators can be programmed to stop at the nearest floor and open their doors. Factories can halt sensitive processes, hospitals can warn surgeons to lift their instruments away from patients, utilities can close valves, and fire stations can open their doors before the shaking might jam them.

For people, the guidance in most countries is to drop to the ground, take cover under sturdy furniture, and hold on. A few seconds are enough to do that, and enough to step away from windows or shelves. They are not enough to run out of a building, and trying to do so can lead to injuries from falling debris or stampedes.

## The Trade-Off Underneath

Every warning system faces the same dilemma. Alert too readily, and people receive warnings for shaking that never comes, or that turns out to be trivial, and they learn to ignore the alarm. Alert too cautiously, and they get no warning for shaking that hurts them. Operators tune thresholds to balance these failures, and they often set different thresholds for different users: an automated system that slows trains may act on a lower bar than a public alert that tells millions of people to take cover.

The systems are still young and still improving. What they offer is modest in time and real in effect: a few seconds in which a surgeon lifts a scalpel, a train brakes, a child ducks under a desk. Measured against the scale of a great earthquake, those seconds are small. Measured in injuries avoided, they are not small at all.

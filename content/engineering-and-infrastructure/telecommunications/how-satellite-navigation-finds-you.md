# How Satellite Navigation Finds You

A phone lying on a car seat knows where it is to within a few meters, and it knows this without sending anything to anyone. The satellite navigation receiver inside it is purely a listener. It picks up faint radio signals falling from satellites about twenty thousand kilometers overhead and, from nothing more than the timing of those signals, works out its position on the Earth's surface. There is no conversation with the satellites, no request and reply. The whole system is built on clocks, and on the fact that radio travels at a known speed.

## Distance From Time

The basic idea can be explained with thunder. If you see lightning and count the seconds until you hear the thunder, you can estimate how far away the strike was, because sound travels at a roughly known speed. A navigation satellite works the same way, except that it uses radio waves moving at the speed of light, and it sends its own timestamp along with the signal.

Each satellite continuously broadcasts a message that says, in effect, "This is satellite number such-and-such, here is exactly where I am, and this signal left me at exactly this moment." The receiver notes when the signal arrives. The difference between transmission time and arrival time, multiplied by the speed of light, gives the distance to that satellite.

One distance places you somewhere on a giant sphere centered on the satellite. A second satellite gives a second sphere, and the two intersect in a circle. A third narrows the circle to two points, one of which is usually absurd, far out in space or deep inside the Earth. In principle, three satellites could fix your position.

## The Clock Problem and the Fourth Satellite

In practice it takes at least four, and the reason is the receiver's clock. Light travels about thirty centimeters in a nanosecond. To measure distances to within a few meters, the receiver would need to know the arrival time of each signal to within a few billionths of a second. The satellites carry atomic clocks that can keep time to that standard, but a phone cannot afford one; its clock is a cheap quartz oscillator that drifts far more than that.

The solution is to treat the receiver's clock error as an unknown to be solved for, alongside its three coordinates. The distances the receiver measures are not true distances but pseudoranges, all thrown off by the same unknown clock offset. With four satellites, there are four equations and four unknowns: east-west position, north-south position, height, and clock error. Solve them together and you get not only a position but also a correction to the receiver's clock, accurate to a tiny fraction of a microsecond. In effect, every navigation receiver becomes a highly precise clock as a by-product of finding its location.

With more than four satellites in view, as is normal, the receiver can solve a more robust overdetermined problem, averaging out errors and checking for faulty measurements.

## The Constellation

The American Global Positioning System, the first of these systems to become widely used, keeps a constellation of a few dozen satellites in medium Earth orbit, at an altitude of roughly twenty thousand kilometers. Each completes an orbit in about twelve hours. The satellites are spread across several orbital planes tilted relative to the equator, arranged so that from nearly anywhere on Earth at any moment, at least four, and usually many more, are above the horizon.

That altitude is a compromise. Lower satellites would move across the sky quickly and each would cover a smaller area, so many more would be needed. Geostationary satellites would sit too low in the sky for users at high latitudes and would provide poor geometry, since they all lie along one arc. Medium orbits give a reasonable number of satellites with good coverage and varied geometry.

Other systems now operate alongside GPS. Russia runs GLONASS, the European Union runs Galileo, and China runs BeiDou, and several countries operate regional systems as well. Modern receivers can often use signals from several of these at once, which means more satellites in view, better geometry, and improved reliability in difficult places such as city streets between tall buildings.

## Einstein in Orbit

The clocks on navigation satellites have to account for relativity, and this is one of the most practical everyday demonstrations of it. Two effects pull in opposite directions. Because the satellites move fast relative to the ground, special relativity predicts that their clocks tick slightly slower as seen from Earth. Because they sit higher in the Earth's gravitational field, general relativity predicts that their clocks tick slightly faster. The gravitational effect is the larger of the two, so on balance the satellite clocks run fast by several tens of microseconds per day relative to clocks on the ground.

That sounds trivial, but at the speed of light, tens of microseconds correspond to many kilometers. Left uncorrected, the error would accumulate into a position drift of kilometers per day. The designers accounted for this by adjusting the frequency of the satellite clocks before launch so that, once in orbit, they tick at the correct rate as seen from the ground. A smaller additional correction is applied in the receiver for the slightly elliptical shape of each orbit.

## Sources of Error

Even with perfect clocks, several factors corrupt the timing measurements. The largest natural one is the ionosphere, the layer of electrically charged gas in the upper atmosphere. Radio signals slow down as they pass through it, and the amount of delay depends on how many free electrons lie along the path, which varies with the time of day, season, and solar activity. Single-frequency receivers use a broadcast model to estimate the delay, which removes part of it. Receivers that pick up signals on two frequencies can do much better, because the ionospheric delay depends on frequency in a known way, and comparing the two lets the receiver measure and cancel it.

The lower atmosphere adds its own smaller delay, influenced by water vapor. Errors in the satellites' broadcast orbits and clocks contribute a little. Near the ground, signals bounce off buildings, vehicles, and terrain before reaching the antenna. This multipath effect can make the receiver measure a longer path than the direct one, and it is a major reason that positions in dense city centers wander.

Geometry matters too. If all the visible satellites are bunched in one part of the sky, the spheres intersect at shallow angles, and small timing errors translate into large position errors. Satellites spread widely across the sky give a sharper fix. Receivers report this quality as a dilution of precision figure.

For many years, the American system also deliberately degraded the accuracy available to civilian users, a policy known as selective availability. It was switched off in 2000, and ordinary receivers improved overnight from an accuracy measured in tens of meters to something much better.

## Getting From Meters to Centimeters

For surveying, construction, farming, and other precise work, a few meters is not good enough. Several techniques improve on it. Differential methods use a reference receiver at a precisely known location. Because the reference knows where it really is, it can calculate the errors in each satellite's signal and broadcast corrections to nearby users, whose signals suffer from nearly the same errors. Satellite-based augmentation systems, used widely in aviation, distribute corrections of this kind over large regions from geostationary satellites.

The most precise approach measures not just the timing of the code on each signal but the phase of the underlying radio carrier wave itself. The carrier's wavelength is around twenty centimeters, and tracking its phase can yield distances accurate to a small fraction of that. The difficulty is that the receiver does not initially know how many whole wavelengths lie between it and the satellite. Real-time kinematic techniques resolve that ambiguity with the help of a nearby base station, and once resolved, they allow positions accurate to a centimeter or two. Tractors steering themselves along crop rows and survey crews staking out buildings rely on this.

## Faint, Precise, and Fragile

The signals that make all this possible are extraordinarily weak by the time they reach the ground, weaker in fact than the background radio noise. Receivers detect them using spread-spectrum techniques: each satellite modulates its signal with a long pseudorandom code, and the receiver generates matching copies and slides them in time until one lines up, at which point the correlation pulls the signal out of the noise. The offset that produces the best match is the timing measurement.

That weakness is also a vulnerability. A modest jammer can drown out navigation signals over a wide area, and more sophisticated equipment can broadcast counterfeit signals that mislead receivers about their position or time. Because so many systems now depend on satellite timing, including mobile networks that synchronize their towers, financial systems that timestamp transactions, and power grids that coordinate their equipment, interference reaches far beyond maps. Engineers increasingly back up satellite time with other sources, such as atomic clocks on the ground and timing distributed over fiber, so that a disruption overhead does not ripple through everything below.

The receiver in the phone, meanwhile, keeps listening. It never says anything back. It simply counts the arrival of signals that left distant clocks a fraction of a second ago, and from that delay it knows where it is.

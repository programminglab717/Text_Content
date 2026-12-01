# How a Signal Rides a Carrier Wave

Turn the dial on an old radio slowly and you hear the process laid bare. Between stations there is hiss. As you approach a station, a whistle or a muddy voice emerges, then sharpens into speech or music as the needle settles on the right spot. Move a little further and it fades again. What you are doing, mechanically, is tuning a circuit to resonate at one particular frequency out of the thousands passing through the antenna at that moment. What the station is doing is impressing a voice onto a radio wave at that frequency in a way your receiver can undo. That second process is modulation, and almost every form of wireless communication, from AM radio to mobile broadband, depends on some version of it.

## Why Not Just Send the Sound?

The first question is why modulation is needed at all. A microphone already produces an electrical signal that follows the sound. Why not feed it straight to an antenna?

There are two reasons. The first is antenna size. An antenna radiates efficiently only when its dimensions are a meaningful fraction of the wavelength it is sending. Audio frequencies run from tens of hertz to a few tens of thousands of hertz, which corresponds to wavelengths of many kilometers. An antenna for raw audio would be absurdly large and still inefficient. Radio frequencies of a hundred megahertz have wavelengths of about three meters, which suits a rooftop or car antenna nicely.

The second reason is sharing. If every station broadcast raw audio, all of them would occupy the same range of frequencies, and a receiver would hear everything at once. By placing each signal onto a different carrier frequency, stations can share the airwaves, each in its own slot, and receivers can pick one out with a tuned filter.

So the transmitter generates a carrier, a steady sine wave at a chosen radio frequency, and changes some property of it in step with the message. A sine wave has three properties that can be varied: its amplitude, or height; its frequency, or how fast it oscillates; and its phase, or where it is in its cycle at a given instant. Every modulation scheme varies one or more of these.

## Amplitude Modulation

The simplest approach is to make the strength of the carrier rise and fall with the audio. When the voice is loud, the carrier swings higher; when it is quiet, the carrier shrinks. Drawn on paper, an amplitude-modulated wave looks like a rapid oscillation inside an envelope whose outline traces the shape of the sound.

The receiver's job is easy. A simple circuit called an envelope detector, which in early crystal sets was little more than a mineral crystal and a fine wire acting as a rectifier, follows the outline of the carrier and recovers the audio. This simplicity was the main reason AM dominated early broadcasting. Receivers could be cheap.

AM has costs. Modulation creates sidebands, copies of the audio spectrum on either side of the carrier frequency, so an AM signal occupies a band roughly twice as wide as the highest audio frequency it carries. Much of the transmitter's power goes into the carrier itself, which carries no information. And AM is vulnerable to noise, because most electrical interference, from lightning to faulty appliances, also affects amplitude. The receiver cannot tell the difference between a change in the signal caused by the voice and one caused by a nearby spark, which is why AM crackles in a thunderstorm. Variants such as single-sideband transmission, which strips away the carrier and one of the sidebands, use power and spectrum more efficiently and have long been used for long-distance voice in the shortwave bands.

## Frequency Modulation

In the 1930s, the American engineer Edwin Howard Armstrong championed a different approach. Instead of varying the carrier's strength, he varied its frequency. A louder sound pushed the frequency further from its center value; the pitch of the sound set how quickly the frequency swung back and forth. The amplitude stayed constant.

Because the information is carried in frequency rather than amplitude, the receiver can clip the signal to a fixed level, discarding most amplitude noise before it ever reaches the speaker. Armstrong also showed that by allowing the frequency to swing over a wide range, a technique known as wideband FM, the system could trade extra bandwidth for a large improvement in fidelity and resistance to noise. FM also displays a capture effect: when two signals on the same frequency arrive at a receiver, it tends to lock onto the stronger one and suppress the weaker, rather than mixing them as AM does.

These properties made FM the medium for high-fidelity broadcasting, and it was also adopted for the sound channel of analog television and for two-way radio systems used by police, taxis, and aircraft. Its main drawback was bandwidth, which is why FM broadcasting found its home in the very high frequency band, where wide channels were available.

Phase modulation, a close relative, varies the phase of the carrier rather than its frequency. In analog form it behaves much like FM, but it becomes far more important in the digital world.

## Going Digital: Symbols and Constellations

Digital communication sends bits rather than continuous waveforms, but it still uses a carrier and still varies amplitude, frequency, or phase. The difference is that instead of changing continuously, the carrier switches among a fixed set of states, each representing a particular group of bits. Each such state, held for a short interval, is called a symbol.

The simplest schemes switch between two states. On-off keying turns the carrier on for a one and off for a zero, which is essentially what a telegraph key did with radio. Frequency-shift keying alternates between two frequencies, the warbling tones that early modems and fax machines made. Phase-shift keying flips the carrier's phase between two values.

To send more bits per symbol, systems use more states. If the carrier can take four distinct phases, each symbol carries two bits. Combining changes in amplitude and phase gives quadrature amplitude modulation, or QAM, in which each symbol is a point on a two-dimensional grid. Engineers draw these grids as constellation diagrams: sixteen points for 16-QAM, each representing four bits, or sixty-four points for 64-QAM, each representing six bits. Modern systems go much further, packing hundreds or thousands of points into the constellation.

There is no free lunch. The more points you pack into the grid, the closer together they sit, and the easier it becomes for noise to nudge a received symbol from one point to its neighbor, causing an error. Dense constellations work only when the signal is strong relative to the noise. That is why mobile devices and Wi-Fi routers constantly adjust their modulation, using dense constellations when reception is excellent and dropping back to sparser, more robust ones as the signal weakens. Error-correcting codes add carefully structured redundancy that lets the receiver repair many of the errors that do occur, pushing reliable communication closer to the theoretical limit that Claude Shannon identified for a channel of a given bandwidth and noise level.

## Many Carriers at Once

Radio signals in cities and buildings rarely travel by a single path. They bounce off walls, vehicles, and hills, and copies arrive at the receiver at slightly different times. For a fast stream of short symbols, these echoes smear one symbol into the next, a problem called intersymbol interference.

The dominant solution today is orthogonal frequency-division multiplexing, or OFDM. Instead of sending one fast stream on a single carrier, OFDM splits the data across many closely spaced subcarriers, each carrying a slow stream of long symbols. Because each symbol lasts much longer than the delay between echoes, the smearing affects only a small fraction of it, and a short guard interval at the start of each symbol absorbs most of the damage. The subcarriers are spaced precisely so that, mathematically, they do not interfere with one another even though their spectra overlap. And because each subcarrier can use its own modulation, the system can load heavily on frequencies that are clear and lightly on those affected by fading or interference.

OFDM and its relatives underpin Wi-Fi, modern mobile networks, digital television and radio broadcasting in many countries, and the digital subscriber line technologies that pushed broadband over old telephone wires. A process that once meant making a single radio wave grow louder and softer now involves thousands of carriers, each nudged into one of many precisely defined states many times per millisecond. The radio dial still works by the same principle, though: find the carrier, and undo whatever was done to it.

# How Analog Signals Become Numbers

Speak into a phone and your voice begins as a pressure wave, a smooth rise and fall in air density that pushes a tiny diaphragm in the microphone back and forth. The microphone turns that motion into a voltage that rises and falls in step with it, continuously, taking every value in between. But the phone's processor cannot do anything with a continuous voltage. It works only with numbers, discrete and finite. Somewhere between the microphone and the processor, a component has to look at the wavering voltage and write it down as a list of numbers. That component is an analog-to-digital converter, and nearly every sensor in modern life, from a thermometer to a camera to a radio receiver, sits behind one.

Converting a signal into numbers requires two separate decisions: when to measure, and how precisely to record each measurement. Each decision introduces its own kind of compromise.

## Sampling: Deciding When

The first step is sampling. The converter takes a snapshot of the voltage at regular intervals, many times per second, and ignores what happens in between. The rate at which it does this is the sampling rate.

It seems at first that this must lose information. The signal keeps changing between samples, and the converter never sees those changes. The surprising result at the foundation of digital signal processing is that, under the right condition, nothing is lost at all. The sampling theorem, associated with Harry Nyquist, Claude Shannon, and others who worked on it in the first half of the twentieth century, says that if a signal contains no frequencies higher than some limit, then sampling it at more than twice that limit captures it completely. From those samples alone, the original continuous signal can in principle be reconstructed exactly.

The intuition is that a signal limited in its highest frequency cannot change arbitrarily fast. Between two closely spaced samples, it simply does not have room to do anything unexpected. Sample fast enough, and there is only one smooth, band-limited curve that passes through all your points.

This is why audio compact discs sample at 44,100 times per second. Human hearing extends up to roughly twenty thousand cycles per second, at best and in young ears; sampling at a little more than twice that rate captures the audible range with some margin for filtering. Telephone systems, which need only enough fidelity for intelligible speech, historically sampled far more slowly.

## Aliasing and the Filter Before the Converter

The condition in the sampling theorem matters enormously. If the signal does contain frequencies above half the sampling rate, a threshold called the Nyquist frequency, those frequencies do not simply disappear. They fold back and masquerade as lower frequencies that were never in the original signal. This is aliasing.

The visual version is familiar from film. A spinning wagon wheel filmed at a fixed frame rate can appear to turn slowly, stand still, or even rotate backward, because the camera samples its position too infrequently to capture the true rotation. Each frame catches the spokes in a position consistent with a slower or reversed motion, and the eye accepts the false interpretation. In audio, an ultrasonic tone above the Nyquist frequency would be recorded as an audible tone at some unrelated lower pitch, and nothing after the converter could distinguish it from a real sound.

The defense is to make sure no such frequencies reach the converter. An anti-aliasing filter, an analog low-pass filter placed in front of the converter, removes content above the Nyquist frequency before sampling. Designing that filter is a real challenge, because analog filters cannot cut off perfectly sharply; there is always a transition band between what passes and what is blocked. This is one reason sampling rates are chosen with some margin above the bare minimum, and, as discussed below, one reason many modern converters sample much faster than necessary.

## Quantization: Deciding How Precisely

The second decision is resolution. Each sample is a voltage that could take any value within some range, but the converter must express it using a fixed number of binary digits. An eight-bit converter can produce 256 distinct output codes; a sixteen-bit converter, 65,536; a twenty-four-bit converter, about sixteen million. The converter divides its input range into that many steps and reports which step the voltage falls into. This rounding is called quantization.

Quantization does lose information, irretrievably. A true value that falls between two steps is reported as one or the other, and the difference is an error that can be as large as half a step. For a complex, busy signal, those errors behave much like a faint random noise added to the signal, known as quantization noise. Each additional bit halves the step size and lowers the noise by about six decibels, a useful rule of thumb. Sixteen bits, the resolution of compact discs, gives a range between the loudest representable signal and the quantization noise floor of roughly ninety-six decibels, wide enough to span from a quiet room to a very loud concert.

For quiet or simple signals, quantization error can be more troublesome than noise, because it becomes correlated with the signal and produces distortion. A pure tone fading toward silence can break into a harsh, grainy buzz as it approaches the size of a single step. The counterintuitive remedy is dither: deliberately adding a tiny amount of random noise before quantization. The noise randomizes the rounding errors, turning distortion into a smooth, benign hiss and allowing even signals smaller than one step to be represented on average. Adding noise to improve quality sounds paradoxical, but listeners and measurements agree that dithered quantization sounds better.

Resolution on a datasheet is also not the same as resolution in practice. Real converters have their own internal noise, slight irregularities in the size of their steps, and sensitivity to the cleanliness of their power supply and reference voltage. Engineers therefore speak of the effective number of bits, a measure of how many bits of resolution a converter actually delivers once all its imperfections are accounted for. A converter advertised at twenty-four bits may deliver noticeably fewer effective bits in real use.

## Ways to Build a Converter

Several distinct circuit architectures exist, each suited to a different combination of speed and precision.

The flash converter is the fastest and the most brute-force. It uses a separate comparator for every possible output step, each comparing the input against a different reference voltage, all at once. The pattern of which comparators say "higher" and which say "lower" reveals the answer in a single step. Flash converters can run at extremely high rates, but the number of comparators doubles with every additional bit, so they are practical only at low resolutions. They appear in places like high-speed oscilloscopes and some radio front ends.

The successive approximation converter works like a game of twenty questions. It first asks whether the input is above or below the middle of the range, then narrows to the middle of whichever half it is in, and so on, deciding one bit per step from most significant to least. It needs only a single comparator and a small internal digital-to-analog converter to generate each trial voltage. Successive approximation converters offer a good balance of moderate speed, good resolution, and low power, and they are found everywhere, including in most microcontrollers.

Pipeline converters split the conversion into stages, each resolving a few bits and passing the remaining error, amplified, to the next stage. Like an assembly line, they can produce a new result every clock cycle even though each individual sample takes several cycles to complete. They suit applications such as video and communications that need both high speed and fairly high resolution.

The sigma-delta converter takes the most surprising approach. It samples at a rate far higher than the signal requires, often many times higher, but with very coarse resolution, sometimes just a single bit. It feeds back the error from each crude measurement and accumulates it, so that over many samples the average of its one-bit outputs tracks the input precisely. A key trick, called noise shaping, pushes most of the quantization noise up to high frequencies, far above the band of interest. A digital filter then removes that high-frequency noise and reduces the sample rate to what is actually needed, leaving a high-resolution result. Because the oversampling relaxes the requirements on the analog anti-aliasing filter and because much of the work is digital, sigma-delta converters dominate high-resolution audio and precision measurement.

## The Other Direction

Everything that comes in through a converter eventually needs to go out again. A digital-to-analog converter turns numbers back into voltages, holding each value until the next one arrives, which produces a staircase approximation of the original waveform. A reconstruction filter after the converter smooths the staircase into a continuous signal, removing the high-frequency images that the stepped output contains. The theory is the mirror image of sampling: with a properly band-limited signal and a good reconstruction filter, the output can be a faithful copy of the original.

It is easy to forget that this round trip happens constantly. A voice call converts sound to numbers in one phone, sends the numbers across the world, and converts them back in another. A digital camera's sensor produces a voltage for each pixel that must be converted before any processing can happen. A car's engine controller reads dozens of sensors through converters many times a second. Each time, someone has chosen a sampling rate, a resolution, a filter, and an architecture, balancing what the signal contains against what the system can afford. The numbers a computer works with are only as good as those choices.

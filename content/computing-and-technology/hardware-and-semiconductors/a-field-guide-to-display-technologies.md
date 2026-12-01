# A Field Guide to Display Technologies

Hold a magnifying glass to almost any screen and the picture dissolves. Where there was a photograph, there is now a grid of tiny colored rectangles or dots, usually red, green, and blue, arranged in rows like tiles. Every image on every screen is an illusion assembled from these subpixels, each glowing or filtering at its own intensity, too small and too close together for the eye to separate at normal viewing distance. What differs between display technologies is how each subpixel produces its light, and those differences explain why some screens have deep blacks, why some can be read in direct sunlight, and why some last for decades while others slowly fade.

This guide walks through the main kinds of display a person is likely to encounter, with notes on how to recognize each and what it does well.

## The Cathode Ray Tube

Few people buy one now, but the cathode ray tube shaped the conventions every later display inherited, including the habit of drawing the picture line by line from top to bottom.

A CRT is a sealed glass vacuum bottle. At its narrow end, a heated cathode emits electrons, which are accelerated toward the wide front face and steered by magnetic coils wrapped around the neck. The inside of the front glass is coated with phosphors, materials that glow when struck by electrons. In a color tube, three electron beams aim at three kinds of phosphor dot or stripe, red, green, and blue, with a perforated metal mask or a grille of fine wires ensuring each beam hits only its own color. The beams sweep across the screen in rows many times a second, and the phosphors glow briefly where they are struck, so that the picture is really a rapidly redrawn trail.

Field marks: great depth and weight, a slightly curved face on older sets, a faint high-pitched whine, static on the glass. CRTs had excellent motion handling and true blacks, since an unstruck phosphor emits nothing. Their drawbacks were bulk, power consumption, and the practical limit on screen size imposed by a glass vacuum envelope.

## The Liquid Crystal Display

The flat screen that replaced the CRT across most of the world works on an entirely different principle. A liquid crystal display does not produce light. It controls light coming from behind.

The key ingredient is a liquid crystal, a material whose rod-shaped molecules flow like a liquid but tend to line up with one another like a crystal. Their orientation can be changed by an electric field, and their orientation affects polarized light passing through them.

A basic LCD pixel stacks several layers. At the back is a light source, the backlight. In front of it is a polarizing filter, which passes only light vibrating in one direction. Next comes a thin layer of liquid crystal between two glass plates whose inner surfaces have been treated so that the molecules align in a particular direction at each plate. In the classic twisted nematic design, the alignment directions at the two plates are at right angles, so the molecules form a gentle quarter-turn helix, and polarized light passing through them is twisted along with them. A second polarizer at the front is oriented to pass this twisted light. With no voltage, light gets through. Apply a voltage across the cell and the molecules tilt to align with the field, the twist disappears, the light is no longer rotated, and the front polarizer blocks it. Intermediate voltages produce intermediate brightness.

Color comes from filters. Each pixel is divided into three subpixels covered with red, green, and blue filters, each with its own liquid crystal cell. And each cell needs its own switch, which is supplied by a thin-film transistor deposited on the glass: hence the term TFT-LCD, and the phrase active matrix, which distinguishes these from older passive displays that were slower and blurrier.

Later designs rearranged the molecules for better results. In-plane switching panels rotate the molecules parallel to the glass, giving more consistent color when viewed from an angle. Vertical alignment panels stand the molecules on end, which helps them block light more completely and produces better contrast.

Field marks: thin and light, no glow from black areas that are fully dark only in a dark room. Look at a black screen in the dark and you will usually see a faint gray glow, because the liquid crystal never blocks the backlight entirely. Viewing angles vary by panel type. The backlight was once a set of thin fluorescent tubes and is now almost always LEDs, which is why such screens are sometimes sold as LED televisions even though the LEDs only provide the backlight.

## Smarter Backlights and Quantum Dots

Because an LCD's black level depends on how well it blocks the backlight, one obvious improvement is to dim the backlight itself where the picture is dark. Local dimming divides the backlight into zones that can be brightened or dimmed independently. Mini-LED backlights push this further with thousands of tiny LEDs and many hundreds or thousands of zones, producing far deeper blacks and brighter highlights. The limitation is that each zone still covers many pixels, so a bright object against a dark background can show a faint halo, sometimes called blooming.

Quantum dots attack color rather than contrast. They are nanoscale semiconductor crystals that absorb light and re-emit it at a wavelength determined by their size. A layer of quantum dots, illuminated by a blue backlight, can produce very pure red and green, letting the display show a wider range of saturated colors than conventional backlights and filters allow. Televisions using this approach are often marketed under names involving the letter Q.

## OLED

An organic light-emitting diode display throws away the backlight entirely. Each subpixel is its own tiny light source, made of thin films of carbon-based semiconductor materials sandwiched between electrodes. When current flows, electrons and holes meet in the emissive layer and release their energy as light, in a color determined by the material.

Because every subpixel produces its own light, it can also produce none. An OLED pixel that is switched off is genuinely black, not merely dim, so contrast in a dark room is effectively unlimited. Response is very fast, viewing angles are excellent, and the panels can be extraordinarily thin and even flexible, which is what makes folding phones possible.

The weaknesses come from the organic materials. They gradually lose efficiency with use, and different colors age at different rates, with blue emitters historically the most troublesome. A static image displayed for a very long time, such as a channel logo or a taskbar, can wear its pattern into the screen as a faint permanent ghost, called burn-in. Manufacturers fight this with pixel-shifting tricks, compensation algorithms, and improved materials. Large OLED televisions often use white-emitting OLEDs combined with color filters, or blue OLEDs combined with quantum-dot color conversion, as alternatives to separately patterned red, green, and blue emitters.

Field marks: perfect blacks in a dark room, with no glow at the edges; extremely thin panels; on phones, an always-on clock that lights only a few pixels, which would be wasteful on a backlit screen.

## Electronic Paper

Electronic paper readers look and behave unlike any of the above. The most common technology is electrophoretic. Each pixel contains tiny capsules or cells filled with a clear fluid in which float charged particles, typically black ones with one charge and white ones with the opposite. A voltage across the cell pulls one color toward the viewing surface and the other away. The particles stay where they were put when the voltage is removed.

That stability, called bistability, is the defining feature. An e-paper screen uses power only when the image changes, so a reader can display a page indefinitely without draining the battery. And because it reflects ambient light like ink on paper rather than emitting its own, it is easy to read in bright sunlight and gentle on the eyes in a way many people find comfortable. The tradeoffs are slow refresh, often with a visible flash as the screen clears accumulated ghosting, and limited color, though color versions using additional particles or filter arrays exist.

## MicroLED and What Comes Next

The technology many engineers regard as the eventual successor to both LCD and OLED is microLED: an array of microscopic inorganic LEDs, one per subpixel, made from the same kinds of compound semiconductors as the LEDs in a flashlight. Like OLED, each pixel emits its own light and can turn fully off. Unlike OLED, inorganic LEDs are extremely bright and durable, with little risk of burn-in.

The difficulty is manufacturing. A high-resolution display needs millions of tiny LEDs, each of which must be grown on a wafer, separated, and placed precisely onto a backplane, with almost none defective. Transferring them in such numbers quickly and reliably has proven very hard, so microLED has so far appeared mainly in enormous, expensive modular video walls and in small displays such as watches and headsets, where a single small chip can carry the whole array.

## Refresh, Resolution, and Other Numbers

A few measurements apply across all of these technologies. Resolution counts the pixels; pixel density, often given in pixels per inch, determines whether individual pixels are visible at a given distance, which is why phones need much higher densities than living room televisions. Refresh rate is how many times per second the image is redrawn. Sixty per second long served as a standard, partly inherited from television practice, while gaming monitors and many phones now refresh at higher rates, which makes scrolling and motion look smoother. Variable refresh rate lets the display wait for the graphics hardware instead of the other way around, eliminating tearing and stutter when frame rates fluctuate.

Peak brightness and contrast together determine how well a display handles high dynamic range content, which encodes a wider span from shadow to highlight than older video standards. Color gamut describes how much of the range of visible colors the display can reproduce.

None of these numbers alone captures what a screen looks like, which is why the magnifying glass remains a good first tool. It shows how the light is made, and once you know that, most of the rest follows.

# The Computer Mouse: A Profile

The first one was made of wood. It was a small hollowed block of carved wood, boxy and hand-sized, with a single button on top and a cord coming out of one end. Underneath, instead of a ball or a light, two metal wheels sat at right angles to each other, their edges touching the table. Push the block forward and one wheel rolled while the other skidded; push it sideways and the roles reversed; push it diagonally and both turned in proportion. Each wheel drove a potentiometer, and the changing resistances told a computer how far the block had moved in each direction.

That device, built at the Stanford Research Institute in the mid-1960s, is now in museum collections. Its descendants sit next to most of the world's desktop computers. Few objects have stayed so recognizably the same in purpose while changing so completely inside.

## Why a Mouse at All

In the early 1960s, Douglas Engelbart's group at SRI was trying to make computers into tools for thinking, and they needed a way for a person to point at something on a screen: a word to delete, a place to insert text, a link to follow. Several pointing devices already existed. The light pen, which detected the screen's glow at the point where it was held, was used in military consoles and in Ivan Sutherland's Sketchpad. Joysticks were familiar from aircraft and radar systems. Engelbart's lab also tried a knee-operated lever, so that both hands could stay on the keyboard, and a tablet-style device.

What distinguished the SRI work was that the team tested the alternatives, timing how quickly and accurately people could select targets on the screen with each one. The light pen had a serious drawback: holding an arm up against a vertical screen for hours was tiring, and the pen and hand obscured what the user was pointing at. Joysticks were imprecise for rapid selection. The device Engelbart had sketched and his chief engineer, Bill English, had built performed best. It rested on the desk, so the arm could relax. It moved in a direct relationship to the cursor. And when you let go of it, it stayed where it was.

The name came from appearance: a small rounded body with a tail-like cord trailing behind. It seems to have been a joke that stuck. SRI applied for a patent on what it described as an x-y position indicator for a display system, and the patent was granted in 1970. The mouse made its public debut in Engelbart's famous 1968 demonstration in San Francisco, where it was one of many startling things on display and not, at the time, the one people talked about most.

## The Rolling Ball

There was a parallel lineage. In the early 1950s a Canadian naval research project built a system for sharing radar and tracking data between ships, and for its operators, engineers mounted a ball in a housing so that it could be rolled by hand to move a marker on a display. The ball they used was reportedly a standard bowling ball. This was a trackball, and trackballs remained in use in air traffic control and military systems for decades.

In Germany in the late 1960s, the electronics company Telefunken produced a pointing device for its mainframe terminals that was essentially a trackball turned upside down: a ball protruding from the bottom of a hand-held housing, rolled across the desk. Whether it should be called the first ball mouse is a matter of definition, but it appeared at around the same time as SRI's work and independently of it.

The ball design became standard because it solved a problem the wheeled mouse had. Two wheels at right angles worked, but diagonal motion made them skid, and the skidding wore them and reduced precision. A ball rolls freely in any direction. At Xerox PARC, where Bill English moved in the early 1970s, engineers developed a mouse in which a ball on the underside touched two perpendicular rollers inside the housing. As the ball turned, it spun the rollers in proportion to the motion along each axis.

## Inside the Ball Mouse

For roughly a quarter-century, the inside of a mouse looked much the same, and it is a neat piece of engineering worth looking at. The ball, usually rubber-coated steel for weight and grip, sat in a cavity open at the bottom. Two shafts, one for horizontal motion and one for vertical, pressed against it, and a third spring-loaded roller held the ball against them. On the end of each shaft was a small wheel with slots cut around its rim, like the spokes of a bicycle wheel.

On either side of each slotted wheel sat a light source, usually an infrared LED, and a pair of light sensors. As the wheel turned, its slots alternately passed and blocked the light, producing a stream of pulses. Counting the pulses gave the distance moved. But a single sensor cannot tell which way the wheel is turning. So each wheel had two sensors placed so that their signals were offset by a quarter of a cycle. If sensor A brightened before sensor B, the wheel was turning one way; if B led A, the other. This scheme, called quadrature encoding, is used in many kinds of rotary sensors, from industrial motors to the volume knobs on stereos.

A small chip inside the mouse counted the pulses and sent the totals to the computer, which moved the cursor accordingly. The mouse reported relative motion only. It had no idea where it was on the desk, only how far it had moved since its last report. That is why you can pick a mouse up, put it down somewhere else, and continue, a trick that would be impossible with a tablet that measures absolute position.

The ball design had a well-known flaw: it picked up dirt. Lint and grime from the desk surface collected on the ball and were transferred to the rollers, building up rings of compacted gunk that made the cursor stutter and jump. Generations of office workers learned to twist off the retaining ring on the bottom of the mouse, drop out the ball, and scrape the rollers clean with a fingernail. Mouse pads, originally made to give the ball a consistent surface with good traction, also helped keep it cleaner.

## Making It Cheap

The mice built at SRI and PARC were expensive, hand-assembled laboratory devices. When Apple decided to ship a mouse with the Lisa and the Macintosh, it needed one that could be manufactured in large numbers at low cost and that would survive being used by people who had never seen a computer. Apple worked with a design firm, Hovey-Kelley Design, which later became part of IDEO, to create a mouse built from molded plastic parts with a simplified mechanism. The resulting device cost a small fraction of what the research mice had, and it set the template for the mass-produced mouse.

Apple also made a choice that defined its products for years: one button. Engelbart's mice had three, and PARC's mice had three. Apple's designers argued that a single button removed a whole category of confusion for beginners, who would never wonder which button to press. Other manufacturers mostly settled on two buttons, using the second for contextual menus, and the argument over how many buttons a mouse should have occupied a surprising amount of attention for a surprisingly long time.

A Swiss company, Logitech, became one of the largest makers of mice, and the mouse market grew rapidly once graphical interfaces became standard on PCs. Microsoft, a software company, entered the hardware market in large part with mice. In the mid-1990s it popularized a small wheel between the buttons, which could be rolled to scroll through documents and web pages and pressed as a third button. The scroll wheel was not wholly new, but its spread changed the device more than any other addition since the ball, because it gave users a way to move through long documents without dragging a scroll bar.

## The Camera Underneath

The ball's replacement was a tiny camera. Early optical mice, developed around 1980, required a special mouse pad printed with a fine grid of lines, and the mouse counted lines as it crossed them. They worked but were finicky, and the pad was easy to lose.

The optical mice that took over the market around the turn of the century work on a different principle. An LED, typically red or infrared, lights the surface under the mouse at a low angle, so that even tiny surface irregularities cast shadows. A small image sensor takes pictures of a patch of surface many hundreds or thousands of times per second. A dedicated processor compares each image with the previous one, finds how far the pattern has shifted, and converts that shift into motion. Paper, wood grain, and cloth all have enough texture to work. Highly polished or transparent surfaces, like glass, give the sensor nothing to track, which is why later designs added laser illumination and other refinements to see detail on smoother materials.

Optical mice had no moving parts to clog, no ball to fall out, and better precision. Within a few years, the ball mouse was gone from store shelves.

## A Device Under Pressure

Long hours of mouse use brought complaints of wrist and forearm strain, and a range of alternative shapes appeared: vertical mice that hold the hand in a handshake position, trackballs revived for people who prefer to keep their arm still, pens and tablets for artists. Laptops introduced the touchpad, which senses a finger's position through changes in capacitance, and phones and tablets did away with the pointer entirely in favor of touching the screen directly.

Even so, the mouse persists at nearly every desk where serious work is done with a computer, for the same reasons it won the tests at SRI. It rests where you leave it. The arm stays relaxed. Small, precise movements are easy, and large ones are fast. The materials inside are unrecognizable to anyone who held the wooden original, but the arrangement of hand, desk, and pointer is very much the one Engelbart's team settled on before most people had ever seen a computer screen.

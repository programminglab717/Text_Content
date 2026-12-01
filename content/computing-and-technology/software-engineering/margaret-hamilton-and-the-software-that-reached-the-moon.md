# Margaret Hamilton and the Software That Reached the Moon

There is a well-known photograph of Margaret Hamilton, taken around the time of the Apollo missions, in which she stands smiling beside a stack of bound paper as tall as she is. The stack is printed source code: listings of the onboard flight software that her team at the Massachusetts Institute of Technology wrote for the Apollo program. The image has become something of an icon, and it captures a real fact about the era. The software that guided astronauts to the Moon was enormous by the standards of its day, written by hand, checked by hand, and ultimately trusted with human lives in a way that no software had been before.

Hamilton's story is partly about that software and partly about what she learned building it: that software was not a minor accessory to hardware, that its errors were systematic rather than random, and that the discipline of building it deserved the same seriousness as any other branch of engineering. Many of the ideas she championed are now so ordinary that it is easy to forget anyone had to fight for them.

## An Accidental Programmer

Hamilton grew up in the American Midwest and studied mathematics in college. She did not set out to work on spacecraft. In the late 1950s she took a job at MIT writing software for the meteorologist Edward Lorenz, whose work on weather prediction would later help found the field of chaos theory. At the time, programming was not widely understood as a profession at all. It was something people learned on the job, often by reading a manual and experimenting, and there were no degree programs in it.

From there she moved to work on the SAGE air defense system, a vast Cold War network of computers built to process radar data and detect incoming aircraft. SAGE was one of the largest software efforts of its time, and working on it gave her early experience with the problems that arise when programs become too large for any one person to hold in their head and when their failures carry serious consequences.

In the 1960s she joined the MIT Instrumentation Laboratory, which had won the contract to develop the guidance and navigation system for Apollo. She eventually led the division responsible for the onboard flight software for both the command module, which carried the crew to lunar orbit and back, and the lunar module, which landed on the surface.

## A Computer With Almost No Room

The Apollo Guidance Computer was a remarkable machine for its time, among the first computers built with integrated circuits, but by later standards it was tiny. Its memory was measured in thousands of words. The program itself was stored in a form called core rope memory, in which wires were threaded through or around small magnetic cores to represent ones and zeros. The ropes were woven by hand in a factory, which meant that once a program was finalized, changing it was a slow physical process rather than a quick edit. Software had to be essentially complete and correct well before each launch.

Within those limits, the software had to do an astonishing amount: navigation, guidance, control of the engines and thrusters, communication with the crew through a numeric keypad and display, and handling of the many things that could go wrong. It had to do several of these at once, in real time, on a machine that could not afford to waste a single cycle.

The design that emerged, developed by several people at the laboratory, included an executive that ran tasks according to their priority and a system for recovering from errors by restarting cleanly from known checkpoints. If the computer became overloaded, it could drop less important work and keep the essential tasks running. This approach would prove its value at the most important moment of the entire program.

## The Alarms Over the Moon

In July 1969, as the Apollo 11 lunar module descended toward the surface, the computer began displaying alarm codes that the crew had not expected to see in flight: 1202, and then 1201. Both meant, in effect, that the computer had more work to do than time to do it. The cause, worked out in detail afterward, was that a radar used for rendezvous with the command module had been left in a configuration that caused it to send the computer a stream of unneeded data, consuming processing time the landing tasks needed.

A simpler system might have frozen or failed. Instead, the computer did what it had been designed to do: it shed lower-priority tasks, restarted its essential work, and kept flying the descent. In mission control, engineers who knew the alarms recognized that as long as they did not recur too often, the guidance was still sound. The landing went ahead. Hamilton later described the episode as a demonstration of why software had to be designed to handle the unexpected, including errors that originated outside the software altogether.

The story is sometimes told as if a single person saved the landing, and it was really the work of many people: the designers of the executive, the engineers who had studied the alarms in simulations, the controllers who made the call under enormous pressure. But Hamilton's insistence on error detection and recovery as first-class concerns, rather than afterthoughts, was part of what made that outcome possible.

## The Program Nobody Would Select

One of the best-known stories about Hamilton's work involves her young daughter, Lauren, who sometimes came with her to the laboratory and played in the simulator. On one occasion Lauren pressed keys that started a prelaunch program, called P01, while the simulation was in the middle of flight. The simulated mission crashed, because starting that program wiped navigation data the flight depended on.

Hamilton wanted to add protection in the software against this mistake. The response, as she later recounted it, was that astronauts were thoroughly trained and would never select the prelaunch program in flight, so the check was unnecessary. Instead, a note was added to the documentation warning against it.

Then, during Apollo 8, the first mission to carry humans around the Moon, astronaut Jim Lovell inadvertently did exactly that. The navigation data was wiped. Hamilton's team worked through the problem on the ground and found a way to restore the necessary information so the crew could continue safely. After that, the protection she had wanted was added.

The episode became, for Hamilton, a lasting lesson about human error and software. Systems should be designed on the assumption that people will make mistakes, including highly trained people under stress, and the software should prevent or catch those mistakes rather than relying on everyone to remember a warning in a manual.

## Naming the Discipline

Hamilton is widely credited with popularizing the term "software engineering" during the Apollo years. Her reason, as she has described it, was to give the work legitimacy. At the time, software was often treated as something less rigorous than hardware, a kind of craft or even an art. She wanted the people writing flight software to be recognized as engineers whose work demanded the same discipline, testing, and respect as the engineers building rockets and spacecraft.

That argument eventually won, so thoroughly that it is now hard to imagine it was ever contested. But during the 1960s it was a genuine position to take, and it shaped how her team worked: rigorous review, exhaustive testing in simulation, careful analysis of what could go wrong, and attention to the interfaces between components, which she came to believe were where many of the most serious errors arose.

## After Apollo

After the Apollo program wound down, Hamilton continued developing ideas from that experience. She co-founded a company, Higher Order Software, in the 1970s and later founded Hamilton Technologies, working on approaches to system design meant to prevent errors from being introduced in the first place, rather than finding them afterward. Her thinking focused on formal ways of specifying how components of a system relate to one another, so that whole classes of interface errors become impossible by construction.

Recognition came gradually and then all at once. NASA honored her contributions, and in 2016 President Barack Obama awarded her the Presidential Medal of Freedom, the highest civilian honor in the United States. By then the photograph beside the stack of listings had begun circulating widely, and she had become a symbol not only of the Apollo achievement but of the women whose contributions to early computing had often been overlooked.

The stack of paper in that photograph is, in a sense, misleading. It suggests that the achievement was the volume of code. The more lasting achievement was the way of thinking that produced it: the conviction that software deserved engineering rigor, that errors should be anticipated rather than merely fixed, and that a system flying people to the Moon had to keep working even when the people, the hardware, or the software itself did something nobody expected.

# The Undertaker, the Operator, and the Automatic Exchange

The story goes that Almon Strowger, an undertaker in Kansas City in the late 1880s, became convinced he was losing business to a rival. When grieving families called the telephone exchange and asked to be put through to an undertaker, the call seemed always to go to the competition. Strowger suspected the operator, who by most tellings was connected by marriage to the other firm. Whether or not his suspicion was fair, his response was remarkable. Instead of complaining, he set out to eliminate the operator altogether, and in 1891 he patented an automatic switch that let callers connect themselves.

The anecdote has been polished over many retellings, but the invention was real, and it marked the start of a long transition. For nearly a century, the central problem of telephony was not the telephone itself but the exchange: the place where any one line had to be connected, on demand, to any other.

## The Problem of Connection

A single telephone wired to another is simple. The trouble begins with the third. If every telephone in a town needed a direct wire to every other, the number of wires would explode as subscribers grew, and the early photographs of cities with forests of overhead lines show how quickly that approach became absurd. The answer was the exchange, a central office where every subscriber's line terminated, and where connections could be made as needed and broken afterward.

The first commercial exchanges appeared within a couple of years of the telephone's invention, in the late 1870s. They used switchboards: panels covered in jacks, one for each subscriber, and cords with plugs at each end that an attendant could use to join two jacks. A caller would signal the exchange, typically by turning a crank that rang a bell or dropped a small shutter on the board, and the attendant would answer, ask for the desired party, and plug the cord into the right jack.

The earliest attendants were often teenage boys, carried over from telegraph offices. They were by many accounts impatient and rude to customers, and companies soon turned to young women, whose courtesy became part of the service. Operating a large switchboard was skilled, demanding work. Operators sat in long rows, reached across boards that held hundreds of jacks, kept track of several calls at once, and followed strict scripts. In big cities, a call between two exchanges required operators at each end to coordinate over trunk lines connecting their offices. Telephone companies became some of the largest employers of women in the industrialized world.

## Strowger's Step by Step

Strowger's machine replaced the operator's hands with ratchets and magnets. In its developed form, the caller sent a series of electrical pulses down the line for each digit, and each pulse stepped a mechanism one position. A switch first moved vertically to select one of several levels, then rotated horizontally to select a contact on that level. Each digit drove one stage, and the stages were chained together so that a number of several digits progressively narrowed the choice from all the lines in the exchange down to one.

Early versions required the caller to press buttons a set number of times, which was error-prone. The rotary dial, which generated the right number of pulses automatically as it spun back to rest, made the system practical for ordinary users. The first automatic exchange based on Strowger's design opened in La Porte, Indiana, in the early 1890s, and independent telephone companies, eager to compete with the dominant Bell interests, adopted automatic switching enthusiastically.

The approach is called direct progressive control, and it has a certain elegance. The switches respond directly to the dialed pulses in real time; there is no central brain. Each dialed digit moves the call one step closer to its destination, which is why it was widely known as step-by-step. Its limitations were the other side of that simplicity. The switches were noisy, wore out, needed constant maintenance, and could not easily handle numbering schemes in which the route a call took did not map neatly onto the digits dialed.

## The Bell System Hesitates

The Bell companies in the United States were slow to embrace automatic switching. They had enormous investments in manual exchanges and highly trained operators, and they doubted that customers wanted to do the work of dialing. They also faced a genuine technical problem in large cities, where the scale and complexity of interconnected exchanges strained the step-by-step design.

When Bell engineers did automate, they often chose more sophisticated systems. The panel switch, introduced in large American cities in the 1920s, used motor-driven selectors moving along tall banks of contacts. Crucially, it introduced a separation between receiving the dialed digits and setting up the connection. A device called a register stored the number and then directed the switches, which meant the routing no longer had to follow the dialed digits one stage at a time. This idea, known as common control, became the organizing principle of every major switching system that followed.

The crossbar switch carried common control further. A crossbar consists of a grid of horizontal and vertical bars; energizing one of each closes a contact at their intersection. The switching elements themselves move only a little, making them quieter, faster, and much more durable than step-by-step mechanisms. Crossbar designs developed in Sweden and the United States, and after the Second World War crossbar exchanges spread widely. The control circuitry, built from relays, decided how to route each call and then operated the crossbar matrix to complete it. A large crossbar office was a hall of tall metal frames chattering softly as relays clicked through their logic.

## When Exchanges Became Computers

The relay logic in crossbar control was, in effect, a special-purpose computer built from electromechanical parts. The obvious next step was to replace it with a general-purpose computer running a program. Bell Labs put the first large stored-program-control exchange into service in the mid-1960s. It still used a kind of metallic switching for the speech path, but the decisions about routing calls were made by software. That allowed new features such as call forwarding, abbreviated dialing, and call waiting to be added by changing programs rather than rewiring frames.

The final step was to make the speech path itself digital. Instead of closing a physical contact to join two wires, a digital exchange converts each voice signal into a stream of numbers and switches calls by shuffling those numbers between time slots. Digital toll switches for long-distance traffic arrived in the 1970s, and digital local exchanges spread through the 1980s. With them, the central office stopped sounding like a machine shop and started looking like a computer room, rows of quiet cabinets in place of clattering frames.

## Tones and Thieves

How exchanges talked to each other evolved alongside how they switched. For long-distance calls in the mid-twentieth century, signaling between offices was carried in-band, meaning the control tones traveled over the same channel as the voice. An idle trunk line was marked by a specific tone, and digits were sent as combinations of audible frequencies.

This design had a famous weakness. Anyone who could play the right tone into the mouthpiece could seize a trunk and dial calls the network believed were coming from another exchange. A subculture of so-called phone phreaks discovered and exploited this, building devices that generated the necessary tones and sometimes making calls around the world for nothing. The vulnerability was ultimately closed by moving signaling out of band. Modern networks carry call-setup information over a separate data network that exchanges messages between switches. Ordinary callers have no access to it, and it allows richer information to travel with each call, such as the caller's number.

The tones people do hear today are a legacy of a different change. Touch-tone dialing, which replaced rotary pulses for subscribers, sends each digit as a pair of simultaneous tones drawn from two groups of frequencies, chosen so that ordinary speech and music would rarely produce the same combination by accident. Those paired tones are still the sound of pressing a button on a telephone keypad.

## What Was Lost and Kept

The automation of the exchange took several generations and was not complete everywhere until late in the twentieth century. Small rural communities in some countries kept manual switchboards, with a local operator who often knew every subscriber personally and might tell a caller that the doctor had gone to the next farm over. That intimacy was exactly what Strowger had distrusted: an operator who knew everyone could also favor someone.

What the automatic exchange offered was impartiality and scale. A machine does not prefer one undertaker over another, and it does not tire at the end of a shift. It also made the telephone network into one of the largest and most complex machines ever built, a distributed system of switches whose descendants still route calls, now mostly as packets of data passing through software, but following a principle first worked out with ratchets and magnets.

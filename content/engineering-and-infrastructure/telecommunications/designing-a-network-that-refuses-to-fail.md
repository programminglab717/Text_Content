# Designing a Network That Refuses to Fail

Network engineers have a dry name for one of the most common causes of outages: backhoe fade. A construction crew digging a trench for a water main or a foundation strikes a buried fiber cable, and suddenly a town, a region, or a major route goes dark. No storm, no cyberattack, no failed software release, just a steel bucket and a bad map. The phrase captures something essential about telecommunications. The network is physical, it runs through a world full of shovels, floods, fires, and rodents, and anything that can break eventually will.

The response, developed over more than a century of telephone engineering and refined for the internet age, is redundancy: building systems so that no single failure takes down the whole. Done well, it makes outages rare and brief. Done carelessly, it creates an illusion of safety that collapses at exactly the wrong moment.

## Two of Everything Is Not Enough

The naive form of redundancy is simply to duplicate equipment. Two routers instead of one, two power supplies in each server, two fiber connections to every building. That helps, but only if the duplicates do not share a hidden weakness.

Consider two fiber cables leased from different providers to connect an office to the outside world. On paper they are independent. In reality, both providers may have run their cables through the same conduit under the same street, or across the same bridge, or into the same building through the same entrance. A single backhoe, a single bridge fire, or a single flooded basement then cuts both. Engineers call this shared risk, and finding it is painstaking work. It involves obtaining detailed route maps from carriers, which they do not always share willingly, and walking the routes to see where they converge.

Real path diversity means physically separate routes, ideally entering a building from opposite sides and following different streets, rail corridors, or highways to different network nodes. Large data centers and telephone exchanges are designed with multiple cable entrances for this reason. Even then, diversity tends to erode over time, as carriers reroute cables, merge with competitors, or consolidate facilities. A design that was diverse when built may not be a decade later.

## Rings That Heal Themselves

For the backbone of telephone networks, engineers developed ring architectures. Instead of connecting a series of offices in a line, where a single cut would isolate everything beyond it, they linked the offices in a closed loop. Traffic between any two nodes can travel either way around the ring. If a cable is cut anywhere on the loop, the equipment at the ends of the break detects the loss of signal and automatically redirects traffic the other way around.

Synchronous optical networking, the standard that dominated fiber transport from the late twentieth century onward, built this protection switching into its design. Its rings were engineered to restore traffic within about fifty milliseconds, short enough that a telephone call in progress would experience only a brief click. Many people had their calls protected in this way without ever noticing.

Ring protection has a cost. Capacity on the protection path must be reserved, sitting idle most of the time, waiting for a failure. As networks grew more meshed, with many interconnected routes rather than simple loops, engineers developed restoration schemes that reroute traffic over whatever spare capacity exists across the mesh. These are more efficient but more complex, and they rely on software making good decisions quickly in the middle of a crisis.

## When the Power Goes Out

A network is only as reliable as its power supply. Telephone exchanges historically ran on direct current from large banks of batteries, traditionally at a nominal forty-eight volts, continuously charged from the commercial grid. If the grid failed, the batteries carried the load seamlessly, and standby generators started to recharge them and supply the office for as long as fuel lasted. This is one reason the traditional landline telephone kept working during blackouts: the exchange was powering the line.

Modern networks have more equipment in more places, and power protection is uneven. Large data centers and core exchanges have elaborate systems with uninterruptible power supplies, multiple generators, and fuel contracts. Cell sites typically have batteries good for some hours, and only some have permanent generators. Roadside cabinets serving neighborhoods may have even less. In a widespread, prolonged power outage after a major storm, networks often fail not because of physical damage but because remote sites run out of battery and no one can reach them with fuel quickly enough.

Fuel logistics can become a weak point in their own right. A generator needs a delivery truck, the truck needs open roads and available fuel, and the crew needs to know which sites are running low. During major hurricanes and floods, telephone buildings have been inundated, with water reaching basement equipment and fuel systems, and restoring service has required pumping out vaults and replacing ruined cables over weeks.

## The Same Bug Everywhere

Hardware failures tend to be independent: one router's power supply burning out says little about another's. Software failures are different. If every switch in a network runs the same code, a flaw in that code can strike all of them at once. Redundancy built from identical components protects against random failures but not against common-mode failures, where the same cause hits every copy.

The classic illustration came in January 1990, when the long-distance network of AT&T in the United States suffered a widespread outage lasting many hours. A recently deployed software update to its switching systems contained a subtle error in the code that handled recovery messages. When one switch reset itself and came back online, the messages it sent to its neighbors triggered the flaw, causing them to reset as well, and those resets triggered further resets. The failure cascaded across the network. Each switch was individually designed to be highly reliable, and the system had been built with redundant links, but the redundancy could not help when every component shared the same defect. Engineers eventually restored service by reducing the message load and then reverting the faulty software.

The lesson has been relearned many times since, in internet routing errors that propagate worldwide and configuration changes that take down entire cloud regions. Modern practice favors staged rollouts, in which new software reaches a small part of the network first, and diversity in critical components, such as using equipment from different vendors on parallel paths, so that one vendor's bug cannot take down everything.

## Fire in the Tunnel

Physical concentration is another hidden risk. In July 2001, a freight train derailed and caught fire inside a rail tunnel beneath Baltimore. The fire burned for days, and fiber cables running through the tunnel, belonging to several carriers, were damaged. Internet traffic across a wider region slowed as networks rerouted around the break. Few people would have thought of a rail tunnel as a critical internet facility, but rights of way along railways are attractive routes for fiber, and many cables ended up sharing the same space.

Similar concentrations exist at major cable landing stations, at the internet exchange buildings where networks interconnect, and at a relatively small number of carrier hotels in big cities, where dozens of networks meet in one structure. These facilities are typically built with great care, but the risk is inherent: if everyone connects at one place, that place matters enormously.

## Testing the Plan

Redundancy that has never been tested is often redundancy that does not work. Generators fail to start because their batteries are dead. Automatic failover triggers a configuration error nobody anticipated. A backup route turns out to lack the capacity to carry the full load. Operators who take reliability seriously test these systems regularly, running generators under load, deliberately failing links to confirm that traffic reroutes, and conducting exercises that simulate the loss of an entire site.

Some organizations go further and inject failures into their live systems on purpose, on the theory that it is better to discover weaknesses on a calm Tuesday afternoon than during a real crisis. The practice can be uncomfortable, but it tends to reveal hidden dependencies that no diagram shows.

## Accepting Imperfection

No network can be made immune to every failure. Each additional layer of protection costs money, adds complexity, and introduces new ways for things to go wrong. Engineers decide how much redundancy is worth paying for based on how critical a service is and how long users can tolerate an outage. A core backbone route or an emergency calling system warrants far more protection than a single home connection.

The best designs share a mindset more than a particular technology. They assume components will fail, look hard for shared risks, test their assumptions, and plan for the failures they cannot prevent. The backhoe will keep digging, and the goal is that when it strikes, someone notices a brief click and nothing more.

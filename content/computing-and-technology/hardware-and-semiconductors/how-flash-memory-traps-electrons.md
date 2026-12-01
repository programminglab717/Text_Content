# How Flash Memory Traps Electrons

Unplug a USB stick, leave it in a drawer for a year, and plug it back in. The photographs are still there. Nothing inside the stick was powered in the meantime; there is no battery, no spinning platter, no magnetized surface. The data survived as a pattern of electrons sitting in microscopic pockets of silicon, held in place by insulating walls so effective that the charge barely leaks out over years. That is flash memory, and the trick at its heart is a transistor that has been given a place to hide electrons.

## A Transistor with a Pocket

An ordinary field-effect transistor has a gate electrode sitting above a channel of silicon, separated from it by a thin insulating layer. Put enough voltage on the gate and the channel conducts; remove it and the channel turns off. The voltage at which the transistor switches on is called its threshold voltage, and in an ordinary logic transistor that threshold is fixed when the chip is made.

A flash memory cell inserts an extra layer into this sandwich. Between the control gate on top and the channel below sits a second conductive layer, the floating gate, completely surrounded by insulator. It is connected to nothing. Electrons placed on it have no conductive path to leave by, so they stay.

Those trapped electrons change how the transistor behaves. Their negative charge partially cancels the effect of any positive voltage applied to the control gate above, so a cell with electrons on its floating gate needs a higher control-gate voltage before its channel turns on. Its threshold has shifted upward. Reading the cell means applying a carefully chosen voltage to the control gate, one between the two possible thresholds, and checking whether current flows. If it does, the floating gate is empty. If it does not, the floating gate is charged. By convention, the empty, conducting state usually reads as a one and the charged state as a zero.

The whole difficulty is getting electrons onto and off of a conductor that is deliberately sealed inside an insulator.

## Forcing Charge Through a Wall

The insulating layer between the channel and the floating gate, called the tunnel oxide, is only a few nanometers thick. At that scale, quantum mechanics offers a way through. Under a sufficiently strong electric field, electrons can tunnel through the oxide barrier even though classically they lack the energy to cross it. This mechanism, called Fowler-Nordheim tunneling, is how many flash designs program and erase their cells. Apply a high voltage to the control gate with the channel held low, and electrons tunnel up from the channel onto the floating gate. Reverse the field and they tunnel back out.

Another programming method, used especially in older NOR-type flash, accelerates electrons along the channel until some of them become energetic enough to jump the barrier onto the floating gate, a process called hot-electron injection. Either way, the voltages involved are much higher than those used for ordinary logic, which is why flash chips include charge pumps that generate the necessary voltages internally from a lower supply.

The tunnel oxide has to satisfy two conflicting demands. It must be thin enough that a strong field can push electrons through it in microseconds, and it must be a good enough insulator that at normal operating voltages the electrons stay put for years. Each programming and erasing cycle stresses it, gradually creating defects in the oxide that can trap charge or open leakage paths. This is the physical origin of flash wear-out. A cell can only be programmed and erased a limited number of times before its oxide is too damaged to hold charge reliably.

## NOR, NAND, and the Price of Density

Flash memory was invented at Toshiba in the early 1980s by a team led by Fujio Masuoka, who is generally credited with the name; the story is often told that a colleague thought the way an entire block could be erased at once was reminiscent of a camera flash. Two main architectures emerged.

In NOR flash, each cell connects directly to a bit line, so any individual cell can be read independently and quickly. That random-access behavior makes NOR suitable for holding code that a processor executes directly, and it long served as the home for firmware in embedded devices. The cost is density, since each cell needs its own contact.

In NAND flash, cells are strung together in series, like beads on a wire, with contacts only at the ends of each string. Reading a single cell requires turning on all the others in the string so they pass current, and only the target cell's state determines whether the string conducts. This makes random access slower, but it eliminates most of the contacts and packs cells far more tightly. NAND is what fills memory cards, phone storage, and solid-state drives. Its economics are what made those things possible.

NAND imposes a peculiar set of rules on anyone using it. Data is read and written in units called pages, typically a few kilobytes. But a page cannot simply be overwritten. Programming can only add electrons to floating gates; to remove them, the cells must be erased, and erasure works only on a much larger unit called a block, containing many pages. So changing a few bytes in the middle of a block would, naively, require reading the whole block, erasing it, and rewriting all of it.

## The Controller Behind the Curtain

No solid-state drive does that. Instead, every flash device contains a controller running firmware called the flash translation layer, which maintains a map between the logical addresses that the computer's operating system believes it is writing to and the physical pages where the data actually lands.

When the computer asks to overwrite a logical address, the controller writes the new data to a fresh, already-erased page elsewhere, updates its map to point to the new location, and marks the old page as stale. Over time, blocks fill up with a mixture of valid and stale pages. A background process called garbage collection then picks blocks with many stale pages, copies the remaining valid pages elsewhere, and erases the whole block so it can be reused. Because this copying adds writes that the computer never asked for, the total amount written to the flash exceeds the amount the user wrote, a ratio known as write amplification. Keeping it low is one of the main goals of controller design.

Operating systems help through a command commonly called TRIM, which tells the drive when files have been deleted so the controller can treat their pages as stale without waiting to be told to overwrite them. Drives also hold back a portion of their raw capacity as spare area, invisible to the user, which gives garbage collection room to work and improves both speed and lifespan.

The controller is also responsible for wear leveling. Because each block can endure only a limited number of erase cycles, the controller spreads writes evenly across all of them, so that a file updated constantly does not burn out one region while the rest of the chip sits fresh. It even occasionally moves static data that never changes, so that the blocks holding it can take a share of the wear.

And it corrects errors. Flash cells are noisy, increasingly so as they shrink and as they age, and raw error rates are far too high to present directly to a computer. Controllers apply powerful error-correcting codes to every page, detect cells whose thresholds have drifted, and retire blocks that become unreliable. A solid-state drive is in this sense a small, specialized computer whose job is to make an imperfect physical medium look like a perfectly reliable array of numbered sectors.

## More Bits per Cell, More Cells per Chip

The simplest flash cell stores one bit: charged or not. But the amount of charge on a floating gate is continuous, and so is the threshold shift it produces. If the controller can distinguish four threshold levels instead of two, each cell stores two bits. Eight levels give three bits; sixteen give four. These are known as single-level, multi-level, triple-level, and quad-level cells, though the term multi-level is sometimes used loosely for anything beyond one bit.

Each additional bit per cell increases density and lowers cost, and each makes life harder. The threshold windows separating adjacent levels become narrower, so reading takes more careful sensing and programming must proceed in small, verified increments. The cells tolerate fewer erase cycles before drift makes the levels indistinguishable. Retention suffers, especially at high temperatures. Drive makers compensate with stronger error correction, smarter controllers, and caching schemes that write incoming data first in a fast single-bit mode and fold it into the denser format later.

Shrinking the cells themselves eventually hit a wall. As planar NAND cells got smaller, the number of electrons representing each bit dropped to a level where losing a handful could corrupt data, and neighboring cells began to interfere with each other. The industry's escape was to build upward. Three-dimensional NAND stacks cell layers vertically, with strings of cells running up through holes etched in a tall stack of alternating films. Instead of shrinking each cell horizontally, manufacturers add more layers, and the layer count has climbed into the hundreds.

Many three-dimensional designs also abandon the conductive floating gate in favor of a charge-trap layer, a film of silicon nitride in which electrons are held at discrete trap sites rather than spread across a conductor. Because the charge does not move freely within the layer, a single defect in the surrounding oxide is less likely to drain the whole cell, which suits the vertical geometry well.

The underlying idea has survived every one of these transformations. Somewhere inside each memory card, behind a controller that hides all of its quirks, electrons are being pushed through a wall a few nanometers thick and left to sit in silence, and the presence or absence of that small crowd is what your photographs are made of.

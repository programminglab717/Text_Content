# Inside a Lithium-Ion Cell

Cut open a cylindrical lithium-ion cell, the kind packed by the hundreds into laptop batteries and by the thousands into electric cars, and you find something that looks less like a chemistry experiment than a roll of tape. Inside the steel can is a long, tightly wound spiral of thin sheets: a dark-coated strip of copper foil, a strip of plastic film, a strip of aluminum foil coated in another dark powder, another strip of film, all rolled together like a jelly roll and soaked in a small amount of liquid. Pouch cells in phones fold or stack the same layers flat. That spiral is where nearly every portable electronic device stores its energy, and almost every quirk of modern battery behavior, from the gradual fade of a phone's charge to the rare and dramatic fire, can be traced to what happens between those sheets.

## Two Hosts and a Traveler

A battery is a device that lets a chemical reaction happen only if its electrons take the long way around, through an external circuit where they can do useful work. In a lithium-ion cell, the reaction involves lithium moving from one material to another, and the cell's cleverness lies in how it does that.

The negative electrode, the anode during discharge, is usually graphite coated onto the copper foil. Graphite is made of stacked sheets of carbon atoms, and lithium atoms can slip in between those sheets, a process called intercalation, without significantly disrupting the structure. The positive electrode, the cathode, is a metal oxide or phosphate coated onto the aluminum foil, a crystal with its own spaces where lithium can sit.

When the cell is charged, lithium is crowded into the graphite. That is a high-energy arrangement; the lithium would much rather be in the cathode material. During discharge, each lithium atom in the graphite gives up an electron and leaves as a positively charged lithium ion. The ion travels through the liquid electrolyte, across the porous plastic separator, and into the cathode crystal. The electron cannot follow that route, because the electrolyte does not conduct electrons. Its only path is out through the copper foil, through the device being powered, and back in through the aluminum foil, where it rejoins the ion in the cathode. Charging reverses the process, using an external power source to push the lithium back into the graphite against its preference.

Because lithium shuttles back and forth between two host materials without either electrode being consumed or rebuilt, early researchers sometimes called this a rocking-chair battery. The electrodes are hotels; the lithium is the guest moving between them.

The voltage of the cell, typically somewhere between three and four volts depending on chemistry and state of charge, reflects how strongly the cathode attracts lithium compared to the anode. The capacity depends on how much lithium the electrodes can hold. The energy is the product of the two, which is why battery researchers spend so much effort on cathode materials that hold more lithium at higher voltage.

## How the Design Came Together

Lithium is an obvious candidate for batteries. It is the lightest metal and gives up its electron readily, so it promises a lot of energy for very little weight. But metallic lithium is ferociously reactive, and early rechargeable cells that used it directly as an anode had a dangerous habit. During charging, lithium did not redeposit smoothly but grew in branching, mossy filaments called dendrites, which could pierce the separator, short the cell internally, and start a fire.

The design that worked came together in steps over roughly two decades. In the 1970s, M. Stanley Whittingham demonstrated a rechargeable cell based on lithium intercalating into titanium disulfide. In 1980, John Goodenough and colleagues showed that lithium cobalt oxide could serve as a cathode at a substantially higher voltage, which greatly increased the potential energy of such cells. Through the 1980s, Akira Yoshino in Japan developed a cell that paired a lithium cobalt oxide cathode with a carbon-based anode, so that the cell contained no metallic lithium at all; the lithium was always held as ions within host materials. That was the crucial step for safety. Sony brought a commercial lithium-ion cell to market in 1991, and the three researchers shared the Nobel Prize in Chemistry in 2019.

## The Layer Nobody Planned

One of the most important components of a working lithium-ion cell is not put there by the manufacturer. It forms by itself.

The electrolyte is typically a lithium salt, often lithium hexafluorophosphate, dissolved in a mixture of organic carbonate solvents. At the voltages where a charged graphite anode sits, these solvents are not stable; they react with the graphite surface and decompose. During the first few charge cycles at the factory, a process called formation, this decomposition builds up a thin film on the anode known as the solid electrolyte interphase. The film lets lithium ions pass but blocks electrons, so once it is established, it prevents further runaway decomposition of the electrolyte.

The solid electrolyte interphase is a necessary evil. Without it, the cell would consume its own electrolyte. But forming it uses up some lithium permanently, and the layer is never perfectly stable. It cracks as the graphite swells and shrinks with each cycle, re-forms over the exposed surface, and slowly thickens, consuming a little more lithium and a little more electrolyte every time. Much of the gradual loss of capacity that every lithium-ion battery owner notices comes from this slow growth.

## Why Batteries Age

Capacity fade has several sources, and they act together. Lithium becomes trapped in the growing interphase layer and can no longer shuttle back and forth. Electrode particles crack under the repeated mechanical stress of swelling and shrinking, losing electrical contact with their neighbors. Cathode materials can slowly change structure, especially when charged to high voltages, and some metal ions can dissolve into the electrolyte and migrate to the anode, where they cause further damage. Internal resistance rises, which shows up as reduced power and more heat under heavy load.

Several conditions accelerate this aging. High temperature speeds up nearly all of the unwanted side reactions, which is why leaving a phone on a hot car dashboard is harmful. Holding a cell at full charge for long periods stresses the cathode and the interphase. Charging very fast, or charging in the cold, risks lithium plating, in which lithium ions arrive at the graphite faster than they can slip between its layers and instead deposit as metal on the surface. Plated lithium can become electrically isolated and lost, and in the worst case can grow into the same kind of dendrites that made early lithium-metal cells dangerous.

This is why many devices now offer settings that stop charging at less than full, or delay the final portion of charging until shortly before the user typically unplugs. It is also why chargers follow a pattern called constant current, constant voltage: they push a steady current until the cell reaches its maximum voltage, then hold that voltage while the current tapers off, rather than forcing more charge in at full rate.

## When Things Go Wrong

The organic solvents in the electrolyte are flammable, and a charged cell contains a lot of energy in a small space. Under normal conditions this is safe. But if a cell is damaged, overcharged, manufactured with a microscopic metal contaminant, or heated beyond a certain point, the protective interphase layer can break down and the electrolyte can begin reacting exothermically with the electrodes. Those reactions release heat, which accelerates further reactions, which release more heat. At higher temperatures some cathode materials begin releasing oxygen, feeding the fire from within. This self-sustaining cascade is called thermal runaway, and once it begins in one cell it can spread to its neighbors.

Battery packs defend against this in layers. Separators are designed so that their pores close if they overheat, stopping ion flow. Cells include vents and sometimes current-interrupting devices. A battery management system monitors the voltage and temperature of every cell or group of cells, prevents overcharging and overdischarging, balances charge among cells so that none drifts out of line, and shuts the pack down if something looks wrong. Electric vehicle packs add cooling systems and physical barriers between cell groups.

## Choosing a Chemistry

Not all lithium-ion cells are alike. The term covers a family of chemistries that differ mainly in their cathodes, each striking a different balance.

Lithium cobalt oxide, the original commercial cathode, offers high energy density and remains common in phones and laptops, but cobalt is expensive and its supply has raised ethical concerns about mining conditions. Nickel-rich layered oxides, which mix nickel with manganese and cobalt or with cobalt and aluminum, deliver high energy for electric vehicles while reducing cobalt content, at the cost of more demanding thermal management. Lithium iron phosphate stores less energy per kilogram but is cheaper, uses no cobalt or nickel, tolerates many more cycles, and is considerably more resistant to thermal runaway. It has grown popular in electric vehicles where range is less critical than cost and longevity, and in stationary storage for the electric grid.

On the anode side, small amounts of silicon are increasingly blended into graphite. Silicon can hold far more lithium than graphite, but it swells enormously when it does, so its use has been limited by the mechanical damage that swelling causes.

The most anticipated change is the solid-state battery, which replaces the flammable liquid electrolyte with a solid one, a ceramic or polymer that conducts lithium ions. That could improve safety and might allow a metallic lithium anode at last, with a large gain in energy density, if dendrites can be kept from growing through the solid. Getting solid electrolytes to conduct ions well, maintain good contact with the electrodes as they swell and shrink, and be manufactured cheaply at scale has proven difficult, and progress has been slower than early enthusiasm suggested.

Until then, the jelly roll remains: two coated foils and two plastic films wound together in a can, with lithium making its quiet commute through the liquid between them every time a screen lights up.

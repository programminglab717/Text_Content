# The Many Countries Inside a Microchip

During the pandemic years of 2020 and 2021, car factories around the world stopped building cars. The vehicles were mostly finished. They had engines, seats, paint, and wheels. What they lacked were a handful of inexpensive chips, the sort that control window motors or manage a dashboard display, worth a tiny fraction of the car's price. Automakers had cut their chip orders when they expected sales to collapse, demand for laptops and game consoles had surged as people stayed home, and when car sales recovered faster than predicted, the chipmakers' capacity had already been promised to others. Lots filled with nearly complete vehicles waiting for parts.

The shortage was a crash course, for politicians and the public alike, in something the electronics industry had long understood: a microchip is not made in a place. It is made across a chain of specialized companies scattered across many countries, each of which has become extraordinarily good at one narrow step, and many of which have few or no competitors. That structure is both the reason chips are so cheap and capable and the reason they are so vulnerable to disruption.

## From Integrated to Fragmented

In the early decades of the industry, the dominant model was the integrated device manufacturer. A company like Intel, Texas Instruments, or Motorola designed its own chips, built them in its own factories, and often packaged and tested them in its own facilities too. Everything happened under one corporate roof, even if that roof stretched across several countries.

The cost of building factories broke that model apart. Each new generation of manufacturing technology required more expensive equipment and more sophisticated cleanrooms, and the price of a leading-edge fabrication plant climbed relentlessly, to the point where only a small number of companies in the world could justify building one. A company that wanted to design chips but could not afford to make them faced a closed door.

The door was opened by the pure-play foundry, a manufacturer that makes chips for other companies and designs none of its own. Taiwan Semiconductor Manufacturing Company, founded by Morris Chang in 1987, pioneered the model at scale. By pooling demand from many customers, a foundry could keep its expensive factories full and spread the cost of each new process generation across a whole industry's worth of designs. That made possible the fabless company, which designs chips and outsources all of the manufacturing. Many of the best-known names in modern computing, including Nvidia, Qualcomm, AMD after it sold off its factories, and Apple in its own chip efforts, rely on foundries to build what they design.

Specialization did not stop there. It cascaded through every layer of the business.

## Following One Chip

Imagine following a single advanced processor from idea to finished part.

It begins as a design, but not one built from scratch. The designers probably license a processor architecture, perhaps from Arm, a British company whose instruction sets and core designs underpin most of the world's smartphones. They buy or license other pre-designed blocks, called intellectual property cores, for things like memory controllers and high-speed interfaces. And they do all of their design work in electronic design automation software, sold by a small group of mostly American companies, of which Synopsys and Cadence are the largest. Modern chips are too complex to design by hand; the software turns descriptions of logic into layouts of billions of transistors and checks that the result will work and can be manufactured.

The finished design goes to a foundry. At the leading edge, the list of companies able to manufacture the most advanced logic chips has narrowed to a very short one, with TSMC the most prominent, Samsung in South Korea a competitor, and Intel working to establish itself as a foundry for outside customers. A large share of the most advanced chipmaking capacity has been concentrated in Taiwan.

The foundry does not build its own tools. Its factories are filled with machines from a separate set of equipment makers, again highly concentrated. ASML in the Netherlands is the only supplier of the extreme ultraviolet lithography scanners required for the finest features. Applied Materials, Lam Research, and KLA in the United States, and Tokyo Electron in Japan, dominate deposition, etching, cleaning, and inspection. Each of those toolmakers, in turn, relies on its own specialized suppliers: German optics for the lithography systems, precision components from smaller firms in many countries.

The foundry also needs materials. Silicon wafers of the required purity come largely from a handful of producers, with Japanese companies prominent among them. Photoresists, specialty chemicals, and ultrapure gases have their own concentrated supply bases. Some inputs are obscure enough that few people outside the industry had heard of them until a disruption made the news; when the war in Ukraine began in 2022, attention turned briefly to the fact that a significant share of the purified neon used in some lithography lasers had been produced there.

After the wafers are finished, they usually travel again, to a company specializing in assembly, packaging, and testing. The wafer is cut into individual dies, each die is mounted in a package that connects it to the outside world and helps it shed heat, and every part is tested. Much of this work is done in Taiwan, China, Malaysia, and elsewhere in Southeast Asia, by firms that most consumers have never heard of. Packaging, once seen as the low-value end of the process, has grown in importance as chipmakers increasingly combine several dies into one package, a direction that requires its own advanced manufacturing.

Only then does the chip go to the company that will build it into a product, which may assemble that product in yet another country, from components sourced from still others.

## Why It Ended Up This Way

It is tempting to look at this map and see a mistake, a fragile arrangement that nobody would have chosen deliberately. That reading misses the logic that produced it.

Semiconductor manufacturing rewards scale with unusual force. The fixed costs of research, design tools, and factories are enormous, while the cost of producing one more chip, once the factory is running, is comparatively small. A company that captures a large share of a given niche can spread its fixed costs across more units, charge less, invest more in the next generation, and pull further ahead. Over decades, this dynamic produced natural near-monopolies at many points in the chain, not through any single act of conquest but through the accumulated advantage of being the best and largest supplier for long enough.

Specialization also concentrates expertise. Running a leading-edge fabrication process involves thousands of steps, each tuned through experience. The knowledge lives partly in documents and partly in the hands and habits of experienced engineers and technicians. A firm that has done nothing but manufacture chips for other companies for decades accumulates a kind of craft knowledge that cannot be bought quickly, no matter how much money is available.

The result has been extraordinary. The steady improvement in computing that everyone now takes for granted depended on the efficiencies of this global division of labor. A world in which every major country insisted on building every link of the chain domestically would almost certainly have produced slower, more expensive chips.

## The Price of Efficiency

The same features that make the system efficient make it brittle. A chain is only as strong as its least redundant link, and the semiconductor chain has many links with one or two suppliers. A fire at a single plant, an earthquake, a drought that limits the water supply that fabrication plants consume in large quantities, a power outage, a trade dispute, or a sudden swing in demand can ripple outward for months.

The industry's planning cycles amplify these shocks. A new factory takes years to build and equip, so capacity cannot respond quickly to demand. Long lead times encourage customers to over-order when supplies look tight, which makes shortages appear worse than they are and can leave inventory gluts when the panic subsides. Chipmakers, burned by past gluts, are cautious about adding capacity, and so the cycle repeats.

There is also the geopolitical dimension, which has come to dominate discussions of the industry. The concentration of advanced manufacturing in Taiwan, and the importance of chips to economic and military power, have turned the supply chain into a matter of national strategy. Governments have responded with export controls aimed at restricting access to advanced chips and the tools to make them, and with large subsidy programs meant to bring manufacturing home. The United States passed the CHIPS and Science Act in 2022; the European Union, Japan, South Korea, India, and China have pursued their own versions.

Whether these efforts can meaningfully rebalance the chain is an open question. New factories can be built, given enough money and time, though they depend on skilled workers who take years to train. But the chain is not a single factory. It is a dense web of suppliers, toolmakers, chemical companies, and specialists, along with the accumulated experience of the people who run them. A leading-edge plant in a new country still needs tools from the Netherlands, Japan, and the United States, wafers and chemicals from established suppliers, and engineers who know how to bring a process up to useful yields.

What can be said with some confidence is that the era in which chips were treated as a purely commercial commodity, made wherever it was cheapest, is over. The car lots full of nearly finished vehicles were a vivid image of a quieter truth. Almost everything with a power switch depends on a sequence of hands passing a silicon wafer across borders, and a world that had forgotten how that sequence worked has been forced to learn it again.

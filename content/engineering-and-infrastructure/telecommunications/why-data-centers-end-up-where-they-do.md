# Why Data Centers End Up Where They Do

Drive through parts of Loudoun County in northern Virginia and you pass building after building with the same unmistakable profile: long, windowless boxes clad in pale panels, surrounded by tall fences, with rows of generators and cooling equipment lined up along their sides. A few decades ago much of that land was farms and fields. It now holds one of the densest concentrations of data centers anywhere in the world. Meanwhile, other clusters have grown in places that seem at first to have little in common: small towns along the Columbia River in Oregon and Washington, suburbs of Dublin and Amsterdam, the outskirts of Frankfurt and Singapore, and the cold edges of Scandinavia.

None of these locations is accidental. A data center is a building that converts electricity into computation and heat, and that has to exchange enormous volumes of data with the rest of the world. Where it can be built depends on a handful of factors that often pull in different directions. Looking at how they trade off explains a good deal about the map.

## Power Comes First

The single most important input is electricity, and lots of it. A large modern facility can draw as much power as a small city, and it draws it continuously, day and night, year round. That demand makes data center operators unusually sensitive to two things: the price of power and whether the grid can supply it at all.

Price explains the Columbia River cluster. The Pacific Northwest has abundant hydroelectric power from large dams, historically sold at low rates, and that drew operators to towns such as The Dalles in Oregon and Quincy in Washington. Similar logic has attracted facilities to Nordic countries with plentiful hydroelectric and other low-carbon generation, and to places where operators can sign long-term contracts for power from new wind or solar farms.

Availability has become, if anything, more important than price. In several established data center regions, utilities have reported that they cannot connect new large loads as quickly as developers want, because the transmission lines and substations needed to deliver the power take years to plan and build. Developers increasingly choose sites based on where there is spare grid capacity or where they can arrange new generation, and some regions that once seemed ideal have become constrained. Large, power-hungry computing workloads have intensified this pressure, pushing operators toward places that can promise very large blocks of electricity.

## Close to the Fiber

Power alone does not make a site. A data center also needs fast, diverse connections to the networks that carry its traffic. Fiber routes tend to follow existing rights of way, along highways, railways, and pipelines, and they converge on hubs where networks meet and exchange traffic.

Northern Virginia's prominence owes a great deal to this. In the early days of the commercial internet, one of the important places where networks interconnected was located in that region, and because networks attracted other networks, the area became a dense meeting point. Once many carriers and content companies were present, a new data center there could connect cheaply and directly to almost anyone. The cluster fed on itself: proximity to other data centers became one of the main reasons to build another.

The same effect shows up in other hubs. Cities with major internet exchanges, such as Amsterdam, Frankfurt, and London, attracted large numbers of facilities because being close to the exchange reduced costs and improved performance. Cities where submarine cables come ashore, such as Marseille or Singapore, attract data centers that serve as gateways between continents.

## How Far Is Too Far

Distance to users matters, but how much depends on the work being done. Light in fiber travels at roughly two thirds of its speed in a vacuum, so every thousand kilometers of cable adds several milliseconds of delay in each direction, and real routes are rarely straight. For interactive services, such as online games, video calls, or financial trading, those milliseconds count, and operators want facilities near the people or markets they serve.

For other workloads, delay barely matters. Training large computational models, processing scientific data, storing archives, or running batch jobs overnight can happen almost anywhere with good power and adequate connectivity. That distinction lets operators split their footprint: smaller facilities near population centers for latency-sensitive traffic, and very large ones in remote areas where land and power are cheap.

A related pattern is the push toward the edge. Some services place modest computing installations in local exchanges, at the base of cell towers, or in regional hubs, close enough to users that responses arrive with minimal delay. These are small compared with the giant campuses, but there are many of them.

## Land, Climate, and Water

A large campus needs a lot of flat, buildable land, ideally with room for expansion, close to power and fiber, and in a jurisdiction that will grant permits quickly. Local governments have often offered tax incentives to attract data centers, seeing them as sources of property tax revenue, construction jobs, and prestige, even though the facilities employ relatively few people once they are running.

Climate plays a role in cooling. Facilities in cooler regions can use outside air or cool water to remove heat for much of the year, reducing the energy spent on mechanical refrigeration. That is part of why cold countries market themselves to operators. Hot regions are not ruled out, but cooling there costs more energy, or more water, or both.

Water has become a sensitive question. Some cooling designs evaporate large quantities of water to remove heat efficiently, and in dry regions that use competes with farms and towns. Operators in water-stressed areas increasingly use designs that consume little water, accepting higher electricity use in exchange, and local communities have begun asking more pointed questions about water during permitting.

## Avoiding Disasters

Because a data center is supposed to run continuously for years, the risk of natural hazards weighs heavily. Operators look at flood maps, earthquake zones, hurricane exposure, and wildfire risk, and they avoid sites downstream of dams or under flight paths when they can. No location is entirely safe, so large operators spread their infrastructure across multiple sites in each region, separated by enough distance that a single fire, flood, or power failure is unlikely to affect them all, yet close enough to keep data synchronized with low delay. Cloud providers describe these as separate zones within a region, and the geography of a region is often designed around that balance.

Political and legal risk matters too. Many countries now require that certain categories of data, such as government records, health information, or financial data, be stored within their borders. These data sovereignty rules have encouraged operators to build in countries they might otherwise have served from a neighboring hub, scattering facilities across more locations than pure economics would suggest.

## Two of Everything, Even at the Fence Line

Redundancy shapes site selection in ways that are easy to miss. Operators want electricity arriving from two independent directions, ideally from separate substations, so that a single failed line or transformer does not black out the facility. A parcel that can be fed from only one substation may be rejected even if the power there is cheap. The same applies to fiber. A data center wants cables entering the property at separate points, following different routes back to the network, so that a single backhoe digging in the wrong place cannot cut every connection at once. Sites at the end of a single road with a single fiber route are far less attractive than sites at a crossroads of several.

These requirements reinforce the clustering effect. Once one large facility has paid for new substations and diverse fiber routes into an area, the next operator can tap into the same infrastructure at lower cost. Utilities and fiber companies, for their part, plan new capacity where demand is already concentrated. Colocation companies, which build facilities and rent space to many customers, deliberately locate near each other and near interconnection points so that tenants can link between buildings cheaply. A field that hosts one data center today often hosts several within a decade.

## Neighbors and Pushback

The growth of data center clusters has not always been welcomed by people living nearby. Residents have raised concerns about the constant hum of cooling equipment, the presence of large banks of diesel generators that are tested regularly, the visual impact of vast windowless buildings, and the new transmission lines needed to feed them. In some places, local governments have tightened zoning, required greater setbacks, or slowed approvals. Some regions that once courted the industry have paused or limited new construction while they assess grid capacity and environmental effects.

These tensions shape where the next wave of facilities goes. Operators look for jurisdictions with available power, a cooperative permitting process, and communities that see more benefit than burden.

## A Map Drawn by Trade-Offs

Put all these factors together and the map makes sense. Northern Virginia has dense connectivity and a self-reinforcing ecosystem. The Columbia River has cheap hydroelectric power and room to build. Nordic countries offer cool air and low-carbon electricity. Major cable landing points and internet exchanges draw facilities that need to sit close to networks. Each location represents a different answer to the same set of questions about power, connectivity, delay, land, water, risk, and politics.

The answer keeps shifting as technology changes. Fiber reaches new places, grids strain in old ones, and the appetite for electricity grows faster than anyone predicted a decade ago. Wherever the next large campus rises, it will be because someone found a spot where enough of those factors line up, at least for now.

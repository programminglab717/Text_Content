# Inside the Data Warehouse

At the end of a quarter, a retail chain's finance director wants to know which product categories grew fastest in the southern region compared with the same quarter last year, broken down by store size. Every piece of information needed to answer that question already exists in the company's computers. Sales are recorded by the point-of-sale system. Store attributes live in a property management database. Product categories sit in a merchandising application. Yet asking the question directly of those systems would be slow, would compete with cashiers ringing up customers, and would require stitching together data that was never designed to be combined. The data warehouse exists because of this mismatch between systems built to record business and systems built to understand it.

## Two Kinds of Work

Databases that run a business day to day are tuned for what is called online transaction processing. Their workload is a flood of small operations: insert this sale, update that inventory count, look up this customer's address. Each touches a few rows, must complete in milliseconds, and must never corrupt anything. Their schemas are normalized so that each fact is stored once, which keeps updates safe and cheap.

Analytical work looks almost nothing like this. A single query may read hundreds of millions of rows but only a handful of columns, aggregating them into sums and averages grouped by time, place, and product. It rarely updates anything. It wants history, often years of it, while operational systems frequently overwrite old values or purge old records. And it needs data from many sources, reconciled to common definitions of what a customer, a product, or a region means.

Running heavy analytics directly on operational databases tends to end badly for both. The analysts get slow answers from schemas not designed for their questions, and the operational systems slow down for customers. By the 1980s, large companies had begun copying operational data into separate systems built for analysis, and the practice acquired a name and a set of competing philosophies.

## Inmon, Kimball, and the Shape of the Model

Two figures dominate the history. Bill Inmon, often called the father of the data warehouse, described it as a subject-oriented, integrated, time-variant, non-volatile collection of data supporting management decisions. His approach favored a central, normalized enterprise warehouse that integrated data from across the organization, from which smaller departmental data marts could be derived. The emphasis was on getting a single, consistent version of corporate truth first.

Ralph Kimball took a more bottom-up path. He argued for building the warehouse from dimensional models, each focused on a business process such as sales, shipments, or claims, and designed above all to be easy for analysts to query and fast for databases to execute. His approach could deliver useful results sooner, with consistency across subject areas maintained through shared, conformed dimensions. Practitioners argued about the two philosophies for years, and in practice most real warehouses borrowed from both.

Kimball's dimensional model is the design most people picture when they think of a warehouse. At its center is a fact table, recording measurable events: each row a sale, with a quantity, a price, a discount. The fact table is long and narrow, consisting mostly of numbers and foreign keys. Around it sit dimension tables, describing the context of each event: the date, the store, the product, the customer, the promotion. A date dimension might have a row for every day, with columns for the day of the week, the fiscal quarter, whether it was a holiday. A product dimension carries the product's name, brand, category, and department. Drawn on a whiteboard, with the fact table in the middle and dimensions radiating outward, the result looks like a star, and it is called a star schema.

The design is deliberately denormalized. The product dimension repeats the category name for every product in that category, something a normalized schema would avoid. But this redundancy makes queries simple: join the fact table to whichever dimensions you need, filter on dimension attributes, group, and sum. It also allows the database to use specialized join strategies for exactly this shape of query.

## Remembering How Things Were

One of the warehouse's distinctive problems is that the context of a fact changes over time. A store is reclassified from medium to large. A customer moves from Texas to Oregon. A product is moved into a different category. If the dimension table simply overwrites the old value, then last year's sales from that customer suddenly appear to have come from Oregon, and historical reports quietly change under the analysts' feet.

Kimball's vocabulary for handling this is the slowly changing dimension. The simplest type overwrites and accepts that history is rewritten. Another adds a new row for the changed entity, with effective start and end dates and a flag for the current version, so that each fact links to the version of the customer or store that was true when the event happened. Others keep the previous value in an extra column. Choosing among these is a business decision disguised as a technical one, because it determines what the organization will consider true about its own past.

## Loading the Warehouse

Data reaches a warehouse through a process traditionally called ETL: extract, transform, load. Extraction pulls data from the source systems, ideally without burdening them. Transformation is where most of the effort goes, cleaning malformed values, reconciling different codes for the same thing, matching customers who appear under slightly different names in different systems, computing derived fields, and looking up the right dimension keys for each fact. Loading writes the result into the warehouse tables, historically in a nightly batch window when the business was quiet.

Teams often describe the transformation layer as where the real work of the warehouse happens, and also where the real cost lives. Every source system has its quirks, and every quirk eventually becomes a rule in the transformation code. When a source changes, a field renamed or a new status code introduced, the pipeline breaks or, worse, keeps running and loads subtly wrong data.

In recent years the order has often been reversed into ELT: load raw data into the warehouse first, then transform it there using SQL. This became practical as warehouses moved to cloud platforms with abundant, elastic compute and cheap storage. It also changed who does the work, since analysts comfortable with SQL can now maintain transformations that once required specialized integration engineers.

## Columns Instead of Rows

The physical design of warehouse databases diverged from operational ones in an important way. Operational databases store each row's values together, which is efficient when you read or write whole rows. But an analytical query summing revenue by region across a billion sales rows needs only two columns out of perhaps forty. Reading entire rows wastes most of the input.

Columnar storage turns the layout sideways, storing all values of one column together. A query reads only the columns it needs. Values in a single column tend to resemble one another, a region column containing only a handful of distinct strings, a date column moving slowly upward, so they compress extremely well, often by large factors. Compressed data means less to read from disk and more that fits in memory. Engines can also operate directly on compressed or encoded values, and process columns in tight vectorized loops that suit modern processors. Research systems in the mid-2000s demonstrated large speedups from this approach, and commercial columnar databases followed. Today virtually every major analytical database stores data in columns.

Before columnar engines became fast enough to aggregate raw facts on demand, many organizations relied on precomputation instead. OLAP cubes stored totals in advance for every combination of chosen dimensions: revenue by month and region, by month and product category, by region and category, and so on up to grand totals. An analyst could slice, dice, drill down, and roll up almost instantly, because the answers already existed. The price was that the cube had to be rebuilt whenever data arrived, its size exploded as dimensions were added, and any question involving a dimension left out of the design could not be asked at all. As columnar storage and cheaper memory made it feasible to compute aggregates from detailed rows in seconds, the role of the standalone cube shrank, though the vocabulary of slicing and drilling survives in nearly every business intelligence tool.

Cloud warehouses added another shift by separating storage from compute. Data lives in inexpensive object storage, while clusters of query servers can be started, scaled, and stopped independently. A heavy month-end workload can borrow a large cluster for an hour; a quiet weekend can run on almost nothing.

## Lakes, and What Comes After

The warehouse's rigor, with every table modeled and every source reconciled before anyone could query it, drew criticism for being slow to adapt. The data lake arose as an alternative: dump everything, structured or not, into cheap storage, and impose structure only when reading. Many lakes became swamps, vast repositories of files no one could find, trust, or interpret. The current fashion, sometimes called a lakehouse, tries to combine the two, keeping data in open file formats on object storage while adding transactional table layers, schemas, and governance on top.

Through all of these changes the original insight holds. The systems that record what a business does and the systems that help it understand what it has done face opposite demands. Pretending otherwise produces slow analytics, fragile operations, and arguments about whose numbers are right. The warehouse, whatever form it takes this decade, is the place where an organization decides what its data means.

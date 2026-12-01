# The Memory Hierarchy and the Cost of Waiting

A useful exercise for anyone who writes software is to rescale the time a processor spends waiting for data into human terms. Suppose a single clock cycle took one second. Reading a value from a register would be instantaneous. Reading from the fastest cache would take a few seconds, about as long as reaching for a pen on the desk. Main memory would take a few minutes, comparable to walking down the hall to a filing cabinet and back. A solid-state drive would take days. A spinning hard disk would take months. Fetching something across the internet from another continent would take years.

The exact ratios vary between machines and drift with each generation, but the shape of the picture has been stable for decades: the gap between how fast a processor can compute and how fast it can be fed is enormous, and it is bridged by a stack of storage layers, each larger, slower, and cheaper per byte than the one above it. That stack is the memory hierarchy, and it explains more about real-world performance than almost any other single idea in computer hardware.

## Why There Must Be Layers

In an ideal world, a computer would have a single memory that was huge, fast, cheap, and permanent. No such technology exists, and the reasons are physical rather than merely commercial.

Speed and size pull against each other. A bigger memory array has longer wires, and signals take time to travel along them and to charge their capacitance. Finding one word among billions requires more levels of decoding than finding one among hundreds. Even at the speed of light, distance matters when a cycle is a fraction of a nanosecond; light travels only a few centimeters in that time, and electrical signals in on-chip wires travel considerably slower.

Different storage technologies also make different bargains. Static RAM, used for caches, stores each bit in a small circuit of cross-coupled transistors, usually six of them. It is fast and holds its value as long as power is applied, but it takes up a lot of silicon per bit. Dynamic RAM, used for main memory, stores each bit as a tiny charge on a capacitor guarded by a single transistor. It is far denser and cheaper per bit, but the charge leaks away and must be refreshed many times a second, and reading a cell is slower and partially destructive. Flash memory, used in solid-state drives, keeps its data without power but is slower still to read and much slower to write. Magnetic disks are cheaper again and slower again.

No single technology wins on every axis, so computers use all of them, arranged so that the fastest and most expensive layers hold the smallest amount of the most urgently needed data.

## The Bet on Locality

A hierarchy would be useless if every access were equally likely to touch any byte in the system. A small fast cache holding a random sliver of memory would almost never contain the thing you wanted. The hierarchy works because programs are not random. They exhibit locality, and the entire design is a bet on it.

Temporal locality means that data used recently is likely to be used again soon. A loop counter is read and written on every iteration. A function's local variables are touched repeatedly while it runs. The instructions of a tight loop are fetched over and over.

Spatial locality means that data near something recently used is likely to be used soon. Programs walk through arrays element by element. Instructions are fetched in sequence until a branch intervenes. Fields of a structure sit next to each other and are often read together.

Caches exploit both. They keep recently used data on the assumption that it will be needed again, and they fetch memory in chunks called cache lines, commonly sixty-four bytes on current general-purpose processors, on the assumption that if you wanted one byte you will soon want its neighbors. When a program honors these assumptions, the vast majority of its accesses are satisfied by the small, fast layers, and the slow layers are consulted rarely. When it violates them, the processor spends most of its time waiting.

## How a Cache Decides

A cache has to answer two questions quickly: is the requested address here, and if not, what should be evicted to make room?

The simplest design, direct-mapped, allows each memory address to live in exactly one cache location, determined by some of the bits of the address. Lookup is fast because there is only one place to check, but two frequently used addresses that happen to map to the same slot will repeatedly evict each other, even if the rest of the cache is empty. At the other extreme, a fully associative cache lets any address occupy any slot, which avoids those conflicts but requires comparing the request against every entry at once, an expensive operation for anything but small caches. Most real caches are set-associative, a compromise in which each address maps to a small set of slots, perhaps eight or sixteen, and can occupy any slot within that set.

When a set is full and a new line arrives, something must go. The ideal policy would evict whichever line will be needed furthest in the future, but the cache cannot see the future. Practical policies approximate least-recently-used eviction, on the theory that the past is a reasonable guide, and modern designs add heuristics to detect access patterns such as one-time streaming reads that would otherwise flush useful data.

Writes add another wrinkle. A write-through cache sends every write onward to the next level immediately, which is simple but generates a lot of traffic. A write-back cache marks modified lines as dirty and only sends them onward when they are evicted, which saves bandwidth at the cost of more complex bookkeeping. In a multicore processor, where each core has private caches, a coherence protocol must also ensure that when one core writes to a line, other cores holding copies either see the update or discard their stale versions. Much of the complexity of multicore design lives in that coordination.

## The Levels in Practice

A contemporary desktop or server processor typically has three levels of cache before main memory. Each core has a small first-level cache, usually split into separate instruction and data halves, that can return data in a handful of cycles. Behind it sits a larger second-level cache, often private to each core, taking somewhat longer. A third-level cache, much larger and usually shared across all the cores on the chip, takes longer still but is far quicker than going off-chip. Some designs add yet another layer, and some stack extra cache memory vertically on top of the processor die to enlarge it without spreading out horizontally.

Below the caches lies main memory, in the form of DRAM modules connected over a memory bus. A trip there costs on the order of a hundred nanoseconds, which at multi-gigahertz clock rates means hundreds of cycles. Below that is storage, where the operating system holds files and, when memory runs short, pages of programs that have been swapped out. Accessing a page that has been moved to storage is so slow by comparison that a system forced to do it constantly can appear to freeze.

Alongside the data caches sits another, less visible cache: the translation lookaside buffer. Programs use virtual addresses, which the processor must translate into physical addresses by consulting page tables held in memory. Walking those tables on every access would be ruinous, so the processor caches recent translations. A program that scatters its accesses across a very large address space can thrash the translation buffer even when its data caches are coping, which is one reason operating systems offer larger page sizes for memory-hungry applications.

## The Memory Wall

For a long stretch of computing history, processor speeds improved much faster than memory latency. Each generation of DRAM got denser and offered more bandwidth, but the time to fetch a single random word fell only slowly. Researchers in the 1990s described this widening gap as the memory wall and warned that processors would eventually spend nearly all their time waiting.

That outcome was held off by a long list of countermeasures, most of them aimed at hiding latency rather than reducing it. Caches grew larger and more numerous. Hardware prefetchers learned to watch access patterns and fetch lines before the program asked for them, which works beautifully for regular strides through arrays and poorly for pointer-chasing through linked structures. Out-of-order execution allowed the processor to keep working on independent instructions while a miss was outstanding, and to have several misses in flight at once. Simultaneous multithreading let a core switch to another thread's instructions while one thread was stalled. Graphics processors took the latency-hiding approach to an extreme, keeping thousands of threads resident so that there was always something ready to run.

Bandwidth got its own attention. Memory buses widened and multiplied. High-bandwidth memory, which stacks DRAM dies and places them beside the processor on a shared substrate with a very wide connection, became standard for graphics and accelerator chips whose appetite for data outstrips what conventional modules can deliver.

## What Programmers Can Do About It

The hierarchy is mostly invisible to software, which is both its triumph and its danger. A program that is algorithmically identical to another can run many times slower simply because of how it lays out and traverses its data.

The classic demonstration is summing a large two-dimensional array. Traverse it in the order it is stored in memory, and each cache line fetched delivers several useful elements before it is evicted. Traverse it in the other order, jumping a full row's width between consecutive accesses, and every access may land on a different line, with most of each fetched line going unused. The arithmetic is the same; the running time can differ dramatically.

Similar lessons recur everywhere. Arrays of compact structures usually beat linked structures scattered across the heap. Grouping the fields that are used together, and separating the ones that are not, keeps hot data dense. Processing data in blocks small enough to fit in cache, rather than sweeping repeatedly over a huge dataset, is the basis of fast matrix multiplication and many database algorithms. In multithreaded code, two threads writing to different variables that happen to share a cache line will bounce that line between their cores, a problem called false sharing that can quietly erase the benefit of parallelism.

None of this requires knowing the exact cache sizes on a given machine. It requires only remembering the rescaled picture: the pen on the desk, the filing cabinet down the hall, the warehouse across town. Every memory access is a trip to one of them, and the processor is much happier when most of the trips are short.

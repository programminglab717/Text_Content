# Caching and the Problem of Knowing When to Forget

A popular product page goes live at nine in the morning. By nine-oh-two, thousands of visitors per second are requesting it, and each request asks the database for the same product description, the same price, the same review summary. The database answers the first few hundred with ease. Then its queue lengthens, response times climb, and connections begin timing out. Nothing about the data has changed in those two minutes. The database is being asked the same question over and over and is dutifully computing the same answer every time.

The remedy is so old and so obvious that it feels like cheating: remember the answer. Store the result of the expensive query somewhere fast, and hand it back to the next person who asks. That is a cache, and it is one of the most effective performance tools in all of computing. It is also, by long-standing reputation, one of the most treacherous. A well-known quip, usually attributed to the programmer Phil Karlton, holds that there are only two hard things in computer science, cache invalidation and naming things. The joke lands because everyone who has run a cache in production has a story about the second half of the problem: not remembering, but knowing when to forget.

## Where Caches Live in an Application

Processors have their own hardware caches, and operating systems cache file data in memory, but the caches that application developers think about most sit higher in the stack, between their code and the systems it depends on.

The simplest is an in-process cache, a dictionary inside the application's memory mapping keys to computed results. Lookups cost almost nothing. But each server keeps its own copy, so a fleet of fifty servers holds fifty independent caches that may disagree, and every cached entry vanishes when a server restarts.

A shared cache service solves those problems by moving the stored values into a separate system that all application servers consult over the network. Memcached, created in the early 2000s to relieve the database load of a busy blogging site, established the pattern: a simple, fast, memory-only key-value store, distributed across many machines by hashing keys, with no persistence and no guarantees beyond best effort. Redis later became the most popular choice for this role, adding richer data structures and optional persistence. A network round trip to such a service is far slower than a local memory access but still much faster than most database queries.

Further out, caches sit at the edges of the network. Reverse proxies in front of web servers store whole rendered pages. Content delivery networks keep copies of images, scripts, and video in data centers near users. Browsers keep their own caches, governed by headers that the server sends. A single page view may pass through half a dozen layers of caching, each with its own idea of how fresh the data is.

## Patterns for Reading and Writing

The most common way to use a shared cache is called cache-aside. The application checks the cache first. On a hit, it uses the stored value. On a miss, it queries the database, stores the result in the cache, and returns it. The cache knows nothing about the database; the application manages both. This pattern is simple and tolerant of cache failures, since a missing cache merely means slower reads.

In a read-through arrangement, the cache itself knows how to load missing values, and the application talks only to the cache. In write-through caching, every write goes to the cache and the database together, keeping them aligned at the cost of slower writes. Write-behind caching accepts writes into the cache and flushes them to the database later, which absorbs bursts of writes but risks losing data if the cache fails before flushing. Each pattern moves the boundary between speed and safety to a different place.

## The Hard Part: Invalidation

A cached value is a claim about the state of the world at the moment it was stored. The moment the underlying data changes, that claim becomes false, and the cache must either be told or find out on its own.

The bluntest approach is a time to live. Every entry expires after a fixed period, perhaps thirty seconds, perhaps a day. After that, the next reader triggers a fresh load. Time-based expiry requires no coordination and is often good enough, but it forces a trade-off with no right answer. A short lifetime keeps data fresh but sends more traffic to the database. A long one protects the database but serves stale data for longer. A price change that takes an hour to appear might be acceptable on a product page and unacceptable in a checkout total.

The more precise approach is explicit invalidation: when the application writes to the database, it also deletes or updates the corresponding cache entries. This sounds straightforward until you try it. The first difficulty is knowing which entries are affected. A change to a product's price may affect the product page, a category listing, a search results page, a recommendations widget, and a cached shopping cart total, each stored under a different key. The dependency graph between data and cached views is rarely written down anywhere.

The second difficulty is ordering. Suppose one request reads a product from the database, gets the old price, and is about to write it to the cache. Meanwhile a second request updates the price in the database and deletes the cache entry. Then the first request finishes and writes the old price into the cache, where it will sit until something else evicts it. Each step was correct by itself; their interleaving left the cache wrong indefinitely. Engineers have developed defenses such as leases, in which the cache hands out a token on a miss and rejects a fill whose token has been invalidated, and versioned keys, in which each update increments a version number embedded in the cache key so that stale fills land under an obsolete name. All of them add complexity, and all of them address only some races.

The third difficulty is that the delete itself can fail. The database write succeeds, the network hiccups, and the cache invalidation is lost. Unless something retries it, or a time to live eventually expires the entry, the stale value persists. Many production systems therefore combine explicit invalidation with a time to live as a backstop, so that every error is at least bounded in duration.

## Stampedes and Cold Starts

Caches create their own failure modes. When a very popular entry expires, every concurrent request misses at the same instant, and all of them run the expensive query together. This is the thundering herd or cache stampede, and it can bring down the database that the cache was protecting. Common defenses include letting only one request recompute the value while others wait or receive the stale version, adding small random variations to expiry times so that related entries do not expire together, and refreshing popular entries in the background before they expire.

A cold cache is a related danger. A system that has grown to depend on a high hit rate may be unable to function at all if the cache is emptied, after a restart or a deployment, because the database was never sized to handle the full load. Teams sometimes discover this only when it happens, and the recovery requires warming the cache gradually while turning away traffic. The cache, introduced as an optimization, has quietly become a load-bearing part of the architecture.

## What to Keep When Space Runs Out

Memory is finite, so a cache must decide what to discard when it fills. The classic policy is least recently used: evict the entry that has gone longest without being accessed, on the theory that the recent past predicts the near future. It works well in many settings but is fooled by scans, where a single pass over many items pushes out the genuinely popular ones. Policies that also consider how often an item has been used, or that track recently evicted keys to detect when an eviction was a mistake, handle such patterns better, and several modern cache libraries use such hybrid approaches.

Measuring a cache matters as much as configuring it. The hit rate tells you what fraction of requests were served without going to the source, but it can mislead: a high hit rate on cheap queries matters less than a modest hit rate on expensive ones. What finally counts is how much load and latency the cache removes, and how badly the system behaves when it is missing.

## A Copy Is a Promise

At bottom, every cache is a copy of data, and every copy is a promise to keep two things in agreement that will naturally drift apart. The same tension appears in database replicas, in denormalized tables, in search indexes, and in the data warehouse, but caches make it unusually visible because they are added so casually. A line or two of code can introduce a cache; the consequences for correctness can take months to surface.

The disciplined approach is to decide, before adding a cache, how stale each kind of data is allowed to be and what happens when the cache is wrong or gone. If the answer is "a few seconds, and nothing bad," caching is easy. If the answer is "never, and money is lost," the cache may not belong there at all. Most data falls somewhere in between, and the hard thing Karlton is said to have named is the work of finding out where.

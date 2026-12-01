# The CAP Theorem and the Limits of Distributed Databases

Picture a database replicated across two data centers, one in Virginia and one in Ireland, so that customers on both sides of the Atlantic get fast responses and the service survives if one site burns down. Everything works beautifully until the morning a fiber cut severs the link between them. Both sites are still running. Both are still receiving requests from customers. A customer in Dublin updates their shipping address; a moment later the same customer, routed through a different network path, checks their account in Virginia. What should the Virginia site say?

It has two choices. It can answer with the address it has, which is now stale, and stay available. Or it can refuse to answer until it hears from Ireland, and stay correct. There is no third option that does both, and the reason is not a shortcoming of any particular product. It is a basic fact about what can be known by machines that cannot communicate. That fact, given a crisp form around the turn of the millennium, is the CAP theorem, and it is probably the most cited and most misunderstood result in distributed systems.

## Three Letters, Carefully Defined

The computer scientist Eric Brewer presented the idea as a conjecture in a keynote talk in 2000, and Seth Gilbert and Nancy Lynch published a formal proof two years later. In its formal version, the theorem concerns three properties of a system that stores data on multiple nodes.

Consistency, in this context, means something specific: every read returns the most recent write, as if there were only a single copy of the data. The technical term is linearizability. It is not the same as the C in ACID, which concerns application-level integrity rules, and the shared word has caused no end of confusion.

Availability means every request received by a non-failing node eventually gets a non-error response. It does not mean high uptime in the everyday sense; it means that a node that is up must answer, not stall or refuse.

Partition tolerance means the system continues to operate even when the network drops or delays messages between nodes, splitting them into groups that cannot talk to each other.

The theorem states that when a partition occurs, a system cannot provide both consistency and availability. The proof is almost embarrassingly short. If two nodes cannot communicate and a write arrives at one, then a read at the other must either return the old value, violating consistency, or wait or fail, violating availability.

## The Misreading of "Pick Two"

The popular summary, "consistency, availability, partition tolerance: pick two," suggests three equally weighted options and three possible combinations. That framing misleads. Partitions are not something a designer chooses to tolerate or not. Networks fail; switches reboot; cables are cut; garbage collection pauses make a healthy node look dead for several seconds. Any system spread across more than one machine will experience partitions, so the real choice is what to do when one happens: give up consistency, or give up availability, for the duration.

A system described as "CA," consistent and available but not partition tolerant, is really a system that assumes the network never fails, which in practice means a single node, or a cluster that behaves unpredictably when the assumption breaks. Brewer himself later wrote that the "two of three" formulation had been misleading and that designers should think instead about how to detect partitions, operate during them, and recover afterward.

It is also worth noticing what the theorem does not say. It says nothing about what happens when there is no partition, which is most of the time. A system can be strongly consistent and highly available during normal operation and make its sacrifice only during the relatively rare intervals when the network is split. And the trade-off need not be global. A system can choose differently for different operations, staying available for adding items to a shopping cart while insisting on consistency for charging a credit card.

## Latency, the Everyday Trade-Off

The database researcher Daniel Abadi pointed out that CAP's focus on partitions obscures a trade-off that matters every single day. Even when the network is healthy, keeping replicas consistent requires coordination, and coordination takes time. If a write in Virginia must be confirmed by Ireland before it is acknowledged, every write pays a transatlantic round trip, which is bounded below by the speed of light in fiber. His extension, known as PACELC, says: if there is a partition, choose between availability and consistency; else, choose between latency and consistency.

This is often the more practical lens. Many systems that advertise themselves as eventually consistent do so not to survive partitions but to answer quickly, allowing a write to be acknowledged by a nearby replica and propagated to distant ones in the background. Many systems that offer strong consistency accept that writes, and sometimes reads, will be slower, especially across regions.

## How Consistent Systems Stay Consistent

A distributed database that chooses consistency needs a way for nodes to agree on the order of writes even when some of them fail. This is the consensus problem, and it is the intellectual core of the field.

The best-known solution is Paxos, devised by Leslie Lamport and described in a paper whose allegorical framing, about the parliament of a fictional Greek island, delayed its acceptance for years. Paxos lets a group of nodes agree on a value as long as a majority of them can communicate. It is famously difficult to understand and harder still to implement correctly, and practical systems use extended variants that agree on a sequence of values, forming a replicated log.

In 2014 Diego Ongaro and John Ousterhout published Raft, a consensus algorithm designed explicitly to be easier to understand. Raft elects a leader, which accepts writes, appends them to its log, and replicates them to followers. An entry is committed once a majority has stored it. If the leader fails, the remaining nodes hold an election, and the rules guarantee that any new leader already has every committed entry. Raft has been adopted widely in databases, configuration stores, and coordination services.

Majority rule is what connects consensus to CAP. With five replicas, any three can make progress. If a partition splits them into groups of three and two, the larger group continues and the smaller one cannot accept writes. The minority side has given up availability to preserve consistency, exactly as the theorem predicts. Spread those replicas across three regions and the system tolerates the loss of any one region, at the cost of every write waiting for at least one remote acknowledgment.

## How Available Systems Reconcile

Systems that choose availability accept writes on whichever replica is reachable and reconcile later. This raises the question of what to do when two replicas accepted conflicting writes to the same record during a partition.

The simplest answer is last write wins: attach a timestamp to every write and keep the latest. It is easy and widely used, and it silently discards data whenever clocks drift or two writes land close together. More careful systems track causality with version vectors, which record how many updates each replica has seen, making it possible to tell whether one version descends from another or whether they are genuinely concurrent. Concurrent versions can be returned to the application to merge, as in the original design of Amazon's Dynamo, where a shopping cart might reappear with items from both branches.

Dynamo-style systems also expose a tuning knob between the two extremes. With N replicas of each record, a client can require that a write be acknowledged by W of them and that a read consult R of them. If R plus W exceeds N, every read set overlaps every write set in at least one replica, so a read will usually see the latest acknowledged write. Lowering R or W makes operations faster and more available while widening the window for stale results. These quorums are often described as giving strong consistency, but on their own, without further machinery for concurrent writes and failed nodes, they fall short of the linearizability the theorem talks about.

A more principled approach uses conflict-free replicated data types, data structures designed so that concurrent updates always merge deterministically into the same result regardless of order. A counter that each replica increments separately and that sums the per-replica counts on read is a simple example; sets, maps, and even collaborative text documents can be built along the same lines. These make availability-first designs far safer, though only for operations that can be expressed within their constraints. No data type can make "withdraw money only if the balance stays positive" safe without coordination.

## Choosing With Eyes Open

The lasting value of CAP is not as a classification scheme for products, a use that led to countless marketing slides and very little insight. Its value is as a reminder that distribution has a price, that the price is paid in either correctness or responsiveness when the network misbehaves, and that someone must decide in advance which to pay.

For the customer in Dublin, the right answer depends on the business. A social media feed can show a slightly stale address without harm. A bank cannot let both sides of a partition approve withdrawals against the same balance. Most real systems contain both kinds of data, and the craft lies in drawing the boundary between them deliberately, rather than discovering it during the next fiber cut.

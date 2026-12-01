# Inside the Processor Pipeline

Picture a laundromat on a Saturday morning with one washer, one dryer, and one folding table. If you wash a load, dry it, fold it, and only then start the next load, three machines spend most of the morning idle. The obvious fix is to start the second load washing as soon as the first moves to the dryer, and to start the third as the first reaches the folding table. No single load finishes any faster. But once the system is full, a clean folded load emerges every cycle instead of every three.

A processor pipeline is that laundromat arrangement applied to instructions. It is one of the oldest and most consequential ideas in computer architecture, and nearly everything that makes a modern processor complicated is a consequence of trying to keep the pipeline full.

## The Classic Five Stages

Executing a single machine instruction involves several distinct jobs. The processor has to fetch the instruction from memory, using the program counter to know where to look. It has to decode the instruction, working out what operation it specifies and which registers it names, and reading the values in those registers. It has to execute the operation, perhaps an addition in the arithmetic logic unit or the computation of a memory address. If the instruction is a load or store, it has to access memory. And finally it has to write the result back into a register.

Textbook designs, descended from the reduced-instruction-set machines developed at Stanford and Berkeley in the early 1980s, split these jobs into five stages separated by pipeline registers: fetch, decode, execute, memory, and writeback. On each tick of the clock, every stage hands its work to the next one and accepts new work from the previous one. In steady state, five instructions are in flight at once, each at a different stage of completion.

The payoff comes from the clock. A non-pipelined processor needs a clock period long enough for one instruction to pass through all the logic from start to finish. A pipelined processor only needs a period long enough for the slowest single stage. Divide the work into five roughly equal pieces, and the clock can in principle run about five times faster, with one instruction completing per cycle. In practice the gain is smaller, because the pipeline registers add their own delay and the stages are never perfectly balanced, but the idea is sound and enormously effective.

The catch is that instructions are not independent loads of laundry. They depend on each other, and they sometimes change which instruction should come next. These situations, called hazards, are where all the engineering goes.

## When Instructions Depend on Each Other

Consider two instructions in a row. The first adds two registers and puts the sum in a third. The second takes that third register and subtracts something from it. In the five-stage pipeline, the second instruction reaches the decode stage, where it reads its registers, while the first is still in execute. The sum has not been written back yet. If the second instruction reads the register naively, it gets the old, stale value. This is a data hazard.

The crudest fix is to stall: freeze the second instruction in decode and insert empty cycles, called bubbles, until the first instruction has written its result. That is correct but wasteful, and in real code dependent instructions are extremely common.

The better fix is forwarding, sometimes called bypassing. The sum exists at the output of the arithmetic unit at the end of the execute stage, even though it will not reach the register file for two more cycles. So the designers add wires and multiplexers that route that output directly back to the input of the arithmetic unit, where the next instruction can use it immediately. Control logic compares register numbers between instructions in adjacent stages and selects the forwarded value whenever there is a match. With forwarding, most back-to-back dependencies cost nothing.

Not all of them, though. A load instruction does not have its value until the end of the memory stage, one stage later than an arithmetic result. If the very next instruction needs the loaded value, even forwarding cannot deliver it in time, and the pipeline must stall for a cycle. Compilers learned to rearrange instructions to put something useful in that slot, an early example of how hardware design and compiler design became entangled.

There are also structural hazards, which occur when two instructions need the same piece of hardware in the same cycle. If instructions and data share one memory port, a load in the memory stage collides with a fetch in the fetch stage. The standard remedy is to duplicate the resource, which is one reason processors have separate instruction and data caches at the first level.

## The Trouble with Branches

The most serious hazards come from branches. A conditional branch says, in effect, "if this condition holds, jump to that address; otherwise continue with the next instruction." The processor does not know which way the branch will go until the condition has been evaluated, which in a simple pipeline happens in the execute stage. But the fetch stage has to fetch something every cycle. By the time the branch resolves, several instructions behind it are already in the pipeline, and they may be the wrong ones.

Early approaches tried to shrink the penalty. Some architectures defined a branch delay slot: the instruction immediately after a branch would always execute, regardless of the branch outcome, and the compiler was responsible for filling that slot with something useful. It was a clean solution for one particular pipeline depth, and it became an awkward historical artifact once pipelines grew deeper.

The approach that won is prediction. The processor guesses which way each branch will go, fetches along the guessed path, and if the guess turns out wrong, flushes the incorrectly fetched instructions and restarts from the right address. The cost of a misprediction is the number of cycles wasted, which grows with the depth of the pipeline. The benefit of a correct prediction is that the pipeline never notices the branch at all.

Branch predictors have become remarkably sophisticated. Simple schemes keep a small counter for each branch that tracks whether it has recently been taken. Better schemes notice that branches correlate with each other: the outcome of one branch often predicts the outcome of the next, so the predictor keeps a history of recent outcomes and uses it to select among counters. Modern predictors combine several such tables of different history lengths and pick whichever has been most reliable. They also maintain a branch target buffer that remembers where taken branches jumped to, so the fetch stage can redirect without waiting even to decode the instruction, and a small return-address stack that predicts where function returns will go. For typical programs, the best predictors are right the large majority of the time, which is what makes deep pipelines practical.

## Deeper, Wider, and Out of Order

Once the basic pipeline worked, designers pushed it in three directions.

The first was depth. Split each stage into smaller pieces, and the clock can run faster still. Through the 1990s and early 2000s, clock speed was the headline number in processor marketing, and pipelines grew long to support it. Intel's Pentium 4 is the well-known extreme, with a pipeline of around twenty stages that was later stretched to more than thirty. Deep pipelines carry real costs: each misprediction throws away more work, forwarding becomes harder, and the pipeline registers consume a growing share of each cycle. More importantly, faster clocks meant more power and more heat. The pursuit of very high frequencies ran into thermal limits, and the industry pulled back to more moderate depths.

The second direction was width. A superscalar processor fetches, decodes, and executes several instructions per cycle, with multiple arithmetic units working side by side. Two independent additions can proceed together. Width multiplies the number of hazards to check, since every instruction in a group must be compared against every other, but it raises the ceiling on throughput beyond one instruction per cycle.

The third direction, and the most transformative, was out-of-order execution. In a strictly in-order pipeline, one instruction waiting on a slow memory load holds up everything behind it, even instructions that have nothing to do with the load. An out-of-order processor decodes instructions into a pool, tracks which ones have their inputs ready, and dispatches ready instructions to execution units as soon as possible, regardless of their original program order. To keep this from producing wrong answers, it renames registers, mapping the handful of architectural registers the program sees onto a larger set of physical registers so that unrelated instructions that happen to reuse a register name do not falsely wait on each other. And it maintains a reorder buffer, which holds completed results until every earlier instruction has also completed, then commits them in program order. To the program, execution appears perfectly sequential. Underneath, the processor may be juggling a large window of instructions at once.

Out-of-order execution combines naturally with branch prediction into speculative execution. The processor does not merely fetch along a predicted path; it executes those instructions, holding their results in the reorder buffer until the branch is confirmed. If the prediction was wrong, the speculative results are discarded and the architectural state rolls back as though nothing happened.

## The Ghosts Speculation Leaves Behind

For years, speculative execution was treated as invisible by construction. Wrong-path instructions were thrown away, so they could not affect the program's results. That assumption turned out to be incomplete. In 2018, researchers disclosed a family of vulnerabilities, given the names Spectre and Meltdown, showing that speculative instructions could leave traces in the caches even after being squashed. An attacker could induce the processor to speculatively read memory it should not access, use the secret value to touch a particular cache line, and then measure access times afterward to infer which line had been touched. The architectural state was clean, but the microarchitectural state had leaked.

The fixes have been a mixture of hardware changes, operating system changes, and compiler changes, and some of them cost performance. More lastingly, the episode changed how architects think about the pipeline. The machinery built to keep instructions flowing, from predictors to caches to speculative windows, is not merely a performance detail hidden beneath the instruction set. It has observable effects, and those effects are part of what a processor actually does.

The laundromat analogy breaks down somewhere around here. No laundromat starts washing a load it has only guessed someone will bring, and none keeps a ledger to un-dry clothes that turned out to belong to the wrong customer. A processor does both, billions of times a second, because the alternative is to leave its machines sitting idle.

# How Graphics Chips Learned to Compute

In the mid-2000s, a curious practice spread through university computer science departments. Researchers with simulations to run, whether of fluid flow, protein folding, or financial models, began buying video game graphics cards and disguising their calculations as pictures. They would encode their numbers as the colors of pixels in a texture, write a small program that the card believed was shading a triangle, and read the resulting image back as the answer. It was awkward, fragile, and occasionally spectacular, with some problems running many times faster than they did on the main processor. Within a few years the disguise was no longer necessary, and within a couple of decades the descendants of those gaming cards had become some of the most sought-after computer hardware in the world.

The story of how that happened is a story about a particular kind of problem, drawing a scene in three dimensions, that turned out to have the same shape as a great many other problems.

## The Shape of the Graphics Problem

Rendering a three-dimensional scene in real time involves a sequence of steps that is easy to describe and enormously repetitive to perform. The scene is built from triangles, each defined by three vertices. Every vertex must be transformed, using matrix arithmetic, from its position in the model to its position in the world, then into the camera's point of view, then onto the flat plane of the screen. The triangles must then be rasterized, broken into the pixels they cover. Each of those pixels, called a fragment at this stage, needs a color, which may depend on textures sampled from images, on the angle of lights, on the surface's material properties. Finally, fragments are compared by depth so that nearer surfaces hide farther ones, and the results are blended into the image.

The crucial property of this work is its independence. Transforming one vertex does not depend on any other vertex. Shading one pixel does not depend on its neighbor. A scene with a million pixels contains a million nearly identical small calculations that could, in principle, all happen at once. A general-purpose processor, built to execute one stream of instructions as quickly as possible, is poorly matched to this. It devotes much of its silicon to branch predictors, large caches, and out-of-order machinery whose purpose is to accelerate a single thread of logic. Graphics wants the opposite: modest speed for each individual calculation, multiplied by enormous parallelism.

## Fixed Function

The first graphics accelerators for personal computers, in the mid-1990s, took over the most repetitive tail end of the pipeline, rasterizing triangles and applying textures, while the main processor still computed the geometry. Companies such as 3dfx, whose Voodoo cards became famous among gamers, showed how much faster and better games could look with dedicated hardware.

In 1999, Nvidia released the GeForce 256 and marketed it as the first "GPU," a graphics processing unit, emphasizing that it moved geometry transformation and lighting onto the graphics chip as well. Whether it deserves the title of first is the kind of question marketing departments enjoy more than historians do, but the term stuck, and so did the direction. The whole rendering pipeline was migrating off the central processor.

These early chips were fixed-function. Each stage of the pipeline was a hardwired circuit that did one thing, with a set of switches and parameters that game developers could configure. You could choose among lighting models and texture blending modes, but you could not write your own. That limited what games could look like, and developers pushed for more control.

## The Programmable Turn

The answer, arriving in the early 2000s, was programmable shaders. Instead of a fixed lighting circuit, the vertex stage became a small processor that could run a short program supplied by the developer for every vertex. The pixel stage got the same treatment. At first these programs were tiny and tightly restricted, written in something close to assembly language, with limited instructions and no loops. Each generation relaxed the limits. High-level shading languages appeared. Floating-point precision improved, which mattered enormously for anyone hoping to use the hardware for something other than pictures.

Eventually the separate vertex and pixel processors were merged into a single pool of unified shader cores that could be assigned to whatever stage of the pipeline needed them at the moment. This was a practical decision, since scenes vary in whether they are limited by geometry or by pixels, but it had a profound side effect. A graphics chip was now, in effect, a large array of identical programmable processors with a graphics pipeline wrapped around it.

That was the moment the researchers with their disguised simulations had been waiting for. The general-purpose GPU movement, often abbreviated GPGPU, had been building through clever tricks with graphics programming interfaces. Academic projects created languages that let programmers express parallel computations without pretending to draw anything, compiling them down to shader programs behind the scenes.

## CUDA and the Opening of the Doors

In 2006 and 2007, Nvidia released CUDA, a platform that let programmers write code for its graphics chips in an extension of the C language, with no graphics concepts involved at all. A programmer wrote a function, called a kernel, and launched it across thousands or millions of threads, each of which could work out its own index and operate on its own piece of data. The hardware itself was adjusted to support this, with shared on-chip memory that threads could use to cooperate and better support for arbitrary reads and writes to memory.

Other efforts followed, including the vendor-neutral OpenCL standard, but CUDA's head start and Nvidia's sustained investment in libraries, tools, and documentation gave it a durable advantage. Scientists ported molecular dynamics codes, weather models, medical image reconstruction, and seismic processing. Supercomputers began pairing conventional processors with graphics accelerators. Cryptocurrency miners discovered that hashing was also embarrassingly parallel and bought graphics cards in such quantities that gamers struggled to find them.

## How a GPU Actually Differs

The architectural philosophy that emerged deserves a closer look, because it explains both what GPUs are good at and what they are not.

A GPU groups threads into bundles that execute in lockstep. Nvidia calls these bundles warps, typically of thirty-two threads; other vendors use different names and sizes. All the threads in a bundle execute the same instruction at the same time, each on its own data, an approach Nvidia describes as single instruction, multiple threads. This lets a single instruction decoder and scheduler serve many arithmetic units, which is a large saving in chip area and power. The cost appears when threads in a bundle disagree about a branch. If half of them take one path and half the other, the hardware must run both paths in turn, with half the threads idle each time. Code with lots of unpredictable, data-dependent branching runs poorly.

The other defining trait is how a GPU handles the slowness of memory. A conventional processor fights memory latency with large caches and speculation, trying to make each individual access fast. A GPU largely accepts that memory accesses will be slow and hides the delay instead. Each processing cluster holds the state of many bundles of threads at once. When one bundle stalls waiting for data, the scheduler immediately switches to another that is ready to run, at essentially no cost. As long as there is enough parallel work to keep the cluster busy, the latency of any individual access stops mattering. This is why GPUs need very large problems to perform well, and why they are paired with memory systems built for bandwidth rather than latency, wide buses feeding specialized graphics memory or, in high-end parts, stacks of high-bandwidth memory placed right beside the chip.

The result is a machine that can be astonishingly fast at the right kind of work: the same operation applied independently across a huge array of data, with regular memory access patterns and little branching. Give it a sequential task with complex control flow and it will lose to an ordinary processor costing a fraction as much.

## The Neural Network Moment

Dense linear algebra, multiplying large matrices together, is close to the perfect GPU workload. It is regular, enormously parallel, and dominated by arithmetic rather than control flow. And dense linear algebra turned out to be most of what training a neural network consists of.

The turning point usually cited came in 2012, when a deep convolutional network trained on a pair of consumer graphics cards won a prominent image-recognition competition by a wide margin. The network itself built on ideas that were decades old; what had changed was that a researcher could now train it in days rather than months. Within a few years, deep learning had reorganized large parts of computer science, and the hardware that made it practical was the graphics card.

Graphics chip designers responded by bending their products toward this new market. They added specialized units for small matrix multiplications at reduced numerical precision, which neural networks tolerate well and which yield much more arithmetic per watt. They built high-speed links to connect many GPUs into a single training system. Data center versions of the chips grew far larger and more expensive than anything sold for gaming, and some dropped the parts of the graphics pipeline that only gaming needs.

There is an irony in this trajectory. The graphics pipeline was the original reason for the chip's existence, and for many of its most important customers it has become a vestige. Yet the core insight that shaped those first accelerators never changed: some problems consist of a vast number of small, independent pieces, and for those problems the right machine is not one fast worker but a great crowd of modest ones, kept busy by a scheduler that never lets them wait.

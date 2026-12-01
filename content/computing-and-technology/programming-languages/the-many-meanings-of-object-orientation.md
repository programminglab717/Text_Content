# The Many Meanings of Object Orientation

Few terms in programming have been argued over as long, or with as little resolution, as "object-oriented." To one programmer it means classes, inheritance hierarchies, and the keyword `new`. To another it means objects that communicate only by sending each other messages, with inheritance as an optional and somewhat suspect extra. A third will say it means bundling data with the functions that operate on it and hiding the internals. All three can point to famous languages that support their view. The disagreement is not a sign that anyone is confused; it reflects the fact that object orientation was never one idea but a cluster of them, which arrived from different places and were combined in different proportions by different languages.

Sorting out those ideas is useful, because many arguments about whether object-oriented programming is good or bad turn out to be arguments about one particular strand of it.

## Simulation in Oslo

The story usually begins in Norway in the 1960s, where Ole-Johan Dahl and Kristen Nygaard at the Norwegian Computing Center were building languages for simulation. Simulating a system such as a harbor, a factory floor, or a network of queues meant modeling many entities, each with its own state and behavior, interacting over time. Their language Simula, particularly the version known as Simula 67, introduced the class as a template describing a kind of entity, and objects as individual instances created from that template. It also introduced subclasses, so that a general class could be specialized: a vehicle class might be refined into trucks and buses that shared common properties while adding their own. And it introduced virtual procedures, which allowed a subclass to supply its own version of an operation that general code could call without knowing which specific kind of object it was dealing with.

Those three ideas, classes, inheritance, and dynamic selection of behavior, form the backbone of what most people now mean by object orientation. They were invented to describe simulated worlds, and it shows: the early examples are full of concrete physical things with obvious taxonomies.

## Messages at Xerox

The phrase "object-oriented programming" itself is generally credited to Alan Kay, who led the group at Xerox PARC that developed Smalltalk in the 1970s. Kay was influenced by Simula but also by biology and by the emerging idea of computer networks. He pictured a program as a collection of small, independent computers, each with its own private state, cooperating by exchanging messages. No object could reach inside another; it could only ask. In Smalltalk, even something as simple as adding two numbers is described as sending the message "plus, with this argument" to the first number, which decides how to respond.

In Kay's later reflections, he emphasized that messaging, not classes or inheritance, was the heart of what he meant. An object in this view is defined by the messages it understands, and the system as a whole works through late binding, deciding at the last possible moment which code will run in response to a message. This makes programs extremely flexible: a new kind of object can be introduced at any time, and as long as it responds to the right messages, existing code will work with it.

## Classes Go Mainstream

The version of object orientation that conquered industry came by another route. In the early 1980s, Bjarne Stroustrup at Bell Labs began extending C with Simula-style classes, producing a language he first called "C with Classes" and later C++. His aim was to bring Simula's organizational benefits to systems programming without giving up C's efficiency. C++ classes were checked statically by the compiler, method calls were resolved at compile time unless explicitly marked virtual, and objects could live directly on the stack or embedded inside other objects, with no garbage collector required.

C++ spread rapidly through the 1980s and 1990s, carried by the popularity of C and by graphical user interfaces, whose windows, buttons, and menus lent themselves naturally to class hierarchies. Java, released by Sun Microsystems in the mid-1990s, adopted a similar class-based model with C-like syntax while adding garbage collection, removing direct pointer manipulation, and requiring essentially all code to live inside classes. C# followed a few years later with a closely related design. By the turn of the century, for a large share of working programmers and for most university curricula, object orientation simply meant the class-based style of these languages.

That style came with its own vocabulary. Encapsulation meant hiding an object's data behind methods, usually by marking fields private. Inheritance meant defining new classes as extensions of existing ones. Polymorphism meant that code written against a general type could operate on objects of any subtype. Textbooks presented these as the three pillars, and generations of students drew diagrams of animals inheriting from mammals inheriting from creatures.

## The Trouble With Inheritance

In practice, inheritance turned out to be the most troublesome pillar. It does two distinct things at once. It reuses code, since a subclass gets its parent's implementation for free, and it declares a type relationship, since a subclass can be used wherever the parent is expected. These two purposes often pull in different directions. A programmer may want to reuse some of a class's code without promising that the new class can stand in for the old one everywhere.

Barbara Liskov articulated the rule that a subtype should be usable anywhere its supertype is expected without breaking the program's correctness, a principle now named after her. The classic illustration is the square and the rectangle. Mathematically a square is a rectangle, so it seems natural to make a square class inherit from a rectangle class. But if rectangles allow their width and height to be set independently, a square cannot honor that behavior without ceasing to be square. Code that works with rectangles may break when handed a square. The taxonomy that seems obvious in the world is wrong in the program.

A related problem, often called the fragile base class problem, arises because subclasses depend on the internal behavior of their parents. If the author of a base class changes how one method is implemented, perhaps having it call another method that it did not call before, subclasses that override that other method may break, even though the base class's public interface has not changed. Deep inheritance hierarchies multiply these dependencies until changes become risky.

The influential book on design patterns published in 1994 by four authors, often called the Gang of Four, advised preferring composition over class inheritance, building objects that contain and delegate to other objects rather than objects that extend other classes. That advice became a widely repeated maxim. Many experienced programmers today use inheritance sparingly, mostly to implement interfaces rather than to share code.

## Other Directions

Not every language took the class-based path. Self, a research language derived from Smalltalk, eliminated classes entirely: objects were created by copying existing objects, called prototypes, and could delegate messages they did not handle to other objects. JavaScript adopted a prototype-based model of this kind, which is why its object system long seemed odd to programmers from Java, and why later versions added class syntax as a more familiar layer over the underlying prototypes.

The Common Lisp Object System took yet another approach, multiple dispatch, in which the method chosen depends on the types of all the arguments, not just the first one. This handles certain problems, such as defining how two different kinds of shapes intersect, more cleanly than single dispatch, which forces the operation to belong to one object or the other.

More recent languages have tended to separate the strands of object orientation and keep only some of them. Go has methods and interfaces but no inheritance; a type satisfies an interface simply by having the right methods, with no declaration required, which is surprisingly close to Kay's message-centered view. Rust offers traits, which describe sets of behavior that types can implement, and deliberately omits implementation inheritance. Both languages lean heavily on composition.

## What Remains

Looking across these variations, a few ideas have proved durable. Grouping data with the operations that maintain its consistency is useful nearly everywhere. Programming against interfaces, so that code depends on what an object can do rather than on exactly what it is, makes systems easier to extend and test. Dynamic selection of behavior lets general code handle specific cases without long chains of conditionals.

What has proved less durable is the idea that modeling a program means building a taxonomy of the problem domain, with every concept placed in a hierarchy. Real domains rarely have clean hierarchies, and software that forces them into one tends to calcify. The more lasting lesson of object orientation may be the one Kay emphasized and the industry initially passed over: that the important thing is what objects say to each other, and that their internals should stay their own business.

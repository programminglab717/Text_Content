# The Foundations Crisis and the Fight Over Mathematical Certainty

In June 1902, the German logician Gottlob Frege received a short letter from a young English philosopher named Bertrand Russell. It was polite, even admiring. Russell said he agreed with Frege on nearly everything and had found his work a great help. Then, in a few lines, he pointed out a contradiction at the heart of it. Frege was at that moment seeing the second volume of his life's work, a project to derive all of arithmetic from pure logic, through the press. He added an appendix acknowledging that the foundation of his system had been shaken.

That letter is often treated as the beginning of what came to be called the crisis in the foundations of mathematics: a period of roughly three decades in which mathematicians and philosophers argued, sometimes savagely, about what mathematics rests on and how its certainty could be secured. The argument produced modern logic, axiomatic set theory, and the theory of computation. It also ended with a result, Kurt Gödel's, that showed one of its central hopes to be impossible.

## Why Foundations Became a Problem

Through most of history, mathematicians did not worry much about foundations. Geometry rested on Euclid's axioms, which seemed self-evidently true. Arithmetic was obvious. The nineteenth century changed that, for several reasons at once.

Non-Euclidean geometry showed that axioms long regarded as self-evident could be denied without contradiction. The calculus, which had been used with spectacular success since Newton and Leibniz, rested on talk of infinitely small quantities that nobody could define coherently, and mathematicians such as Augustin-Louis Cauchy and Karl Weierstrass spent decades rebuilding it on the notion of limits, defined in terms of real numbers. That pushed the question back: what are the real numbers? Richard Dedekind and others answered by constructing them from rational numbers, and the rationals from the whole numbers, so that all of analysis came to rest on arithmetic and on the notion of a set.

Then Georg Cantor developed a theory of sets that treated infinite collections as completed objects and showed that there are different sizes of infinity. Cantor's theory was powerful, but it was also controversial, and by the end of the century he himself had noticed that certain very large collections, such as the collection of all sets, led to trouble if treated as sets.

Frege's project was the most ambitious response to this situation. He wanted to show that arithmetic was really part of logic, that numbers could be defined from purely logical notions and their properties proved by logical laws alone. He invented a formal notation for logic far more powerful than anything before it, and in it he set out to carry out the reduction. One of his basic laws allowed any well-defined property to determine a collection: the collection of all things having that property.

## Russell's Paradox

Russell's contradiction attacks exactly that law. Some collections are members of themselves, at least in principle: the collection of all collections with more than one member has more than one member. Most are not: the collection of all teacups is not a teacup. So consider the collection of all collections that are not members of themselves. Is it a member of itself? If it is, then by its definition it is not. If it is not, then it satisfies the condition for membership, so it is. Either answer contradicts itself.

The paradox is easy to state and impossible to dismiss, because it arises from the simplest assumption about collections: that any clear condition picks one out. If logic allowed it, logic was inconsistent, and anything at all could be proved.

Russell's own response, developed with Alfred North Whitehead, was the Principia Mathematica, published in three large volumes between 1910 and 1913. It avoided the paradox by organizing objects into a hierarchy of types, so that a collection could only contain things of a lower type and the question of a collection containing itself could not even be asked. The system worked, in the sense that no contradiction was found in it, but it was enormously cumbersome, and it needed additional assumptions that did not look much like pure logic. The Principia proves elementary facts of arithmetic only after hundreds of pages of preliminaries, and few mathematicians ever worked inside it.

## Axioms for Sets

A more practical response came from Ernst Zermelo, a mathematician at Göttingen. In 1908 he proposed a list of axioms for set theory that avoided the paradoxes by being more cautious about which collections exist. Instead of allowing any property to define a set, his axioms allowed you to use a property to carve a subset out of a set you already have, and they listed specific ways of building new sets from old: pairs, unions, power sets, and so on. The collection of all sets that are not members of themselves simply cannot be formed.

Zermelo had already stirred controversy a few years earlier by proving that every set can be well-ordered, using a principle now called the axiom of choice. This principle says, roughly, that given any collection of nonempty sets, one can choose an element from each, even if there are infinitely many and no rule specifies the choice. Many mathematicians objected that such a choice was meaningless without a rule. Others pointed out that they had been using the principle implicitly for years. The axiom of choice became the focus of a long dispute about what it means for a mathematical object to exist.

Zermelo's axioms, refined in the early 1920s by Abraham Fraenkel and others, became the system now known as ZFC, which most mathematicians regard as the standard foundation for their subject. But in the 1910s and 1920s it was one option among several, and the deeper question remained. Even if the known paradoxes had been avoided, how could anyone be sure no new contradiction lurked somewhere in the system?

## Brouwer's Revolt

The most radical challenge came from the Dutch mathematician L. E. J. Brouwer, who had made major contributions to topology before turning to foundations. Brouwer argued that mathematics is a mental construction, and that a mathematical object exists only if it can, at least in principle, be constructed. On this view, which he called intuitionism, much of classical mathematics was illegitimate.

In particular, Brouwer rejected the unrestricted use of the law of the excluded middle, the principle that every statement is either true or false. For finite collections, he accepted it, because one can always check. But for infinite collections, asserting that either some number has a property or none does, without being able to find such a number or prove none exists, was in his view an empty claim. Proofs by contradiction that a thing exists, without showing how to find it, would not do. Large parts of analysis, including theorems that working mathematicians used every day, would have to be rebuilt or abandoned.

Brouwer attracted some prominent followers. Hermann Weyl, one of the most gifted mathematicians of his generation and a student of Hilbert, declared for a time that Brouwer's was the revolution of the future.

## Hilbert's Program

David Hilbert, the most influential mathematician of the era, found this intolerable. He believed Cantor's set theory and classical analysis were among the great achievements of human thought and would not see them sacrificed. His answer, developed through the 1920s, was a plan to secure classical mathematics once and for all.

Hilbert proposed to formalize mathematics completely, as a system of symbols manipulated according to explicit rules, and then to prove, using only very simple, finite, concrete reasoning that even Brouwer would accept, that the system could never produce a contradiction. The infinite objects of classical mathematics would be justified not by intuition but by a proof that reasoning about them was safe. If this consistency proof could be achieved, the paradoxes would be banished and the intuitionist objections would lose their force.

The dispute was not only intellectual. In 1928 Hilbert, who was the chief editor of the leading journal Mathematische Annalen, maneuvered to remove Brouwer from its editorial board, provoking a bitter quarrel among the editors. Einstein, who was one of them, refused to take sides and called the whole affair a war of frogs and mice.

## How It Ended

The crisis did not end with a victory for any side. In 1930 and 1931, Kurt Gödel, a young logician in Vienna, proved his incompleteness theorems, which showed that any consistent formal system strong enough to express ordinary arithmetic contains true statements it cannot prove, and cannot prove its own consistency. Hilbert's program, in its original form, could not be carried out.

Yet the program did not simply fail. The effort to formalize mathematics produced the modern discipline of mathematical logic, and the work of Alan Turing, Alonzo Church, and others on what can be computed grew directly out of questions Hilbert had posed. Brouwer's intuitionism did not overthrow classical mathematics, but it lived on in constructive mathematics and found unexpected relevance in computer science, where a proof that something exists is often required to come with a way to build it. And most working mathematicians settled into a pragmatic position, adopting ZFC as a foundation, accepting that its consistency could not be proved from within, and getting on with their work.

Frege, the man who received the letter in 1902, never fully recovered his project. Russell's paradox is still taught in the first week of courses in set theory, a reminder that the simplest assumptions are the ones most worth checking.

# Kurt Gödel and the Sentence That Talks About Itself

In early September 1930, mathematicians and philosophers gathered in Königsberg for a conference on the theory of knowledge in the exact sciences. The program was dominated by the great foundational schools of the day: logicism, intuitionism, and Hilbert's formalism, each represented by a prominent speaker. On the last day, at a round-table discussion, a slight, bespectacled twenty-four-year-old from Vienna made a brief remark. He said that one could give examples of statements that are true but cannot be proved in the formal system of classical mathematics.

Hardly anyone seems to have noticed. The published report of the discussion barely registers the comment. But one listener understood immediately. John von Neumann, the young Hungarian prodigy and one of Hilbert's most brilliant collaborators, took the speaker aside afterward to ask about it. Within weeks, von Neumann had independently realized a further consequence, only to learn that the young man, Kurt Gödel, had already found it and submitted it for publication.

## A Quiet Young Man in Vienna

Gödel was born in 1906 in Brünn, in Moravia, then part of the Austro-Hungarian Empire and now the Czech city of Brno, into a prosperous German-speaking family. As a child he was so persistently curious that his family nicknamed him Mr. Why. He suffered a bout of rheumatic fever and became convinced, for the rest of his life, that it had damaged his heart, the first sign of a lifelong anxiety about his health.

He went to the University of Vienna in the mid-1920s, intending to study physics, and moved to mathematics and logic. Vienna at the time was home to a remarkable circle of philosophers and scientists, the Vienna Circle, who met to discuss the logical foundations of knowledge and who championed the view that meaningful statements must be either verifiable by experience or true by logic alone. Gödel attended their meetings but did not share their philosophy. He was a Platonist, convinced that mathematical objects exist independently of us and that mathematical truth is something discovered, not invented.

His doctoral dissertation, completed in 1929, proved the completeness of first-order logic: every statement that is true in every interpretation of a first-order system can be derived using its rules of proof. It was a fine result, and it established that, at the level of pure logic, truth and provability match up exactly. His next result would show that, once arithmetic enters the picture, they come apart.

## What the Theorem Says

Gödel's paper appeared in 1931 under a title that translates as On Formally Undecidable Propositions of Principia Mathematica and Related Systems. Its main results are now called the first and second incompleteness theorems.

The first theorem says, roughly, that any consistent formal system capable of expressing ordinary arithmetic of the whole numbers contains a statement that can neither be proved nor disproved within the system. Given the right kind of system, there will always be such undecidable statements, and adding the undecidable statement as a new axiom simply produces a new system with its own undecidable statement.

The second theorem says that such a system, if consistent, cannot prove its own consistency. Any proof that arithmetic is free from contradiction would have to use methods stronger than arithmetic itself.

The details matter. The theorems apply to formal systems, in which the axioms can be listed by a mechanical procedure and proofs can be checked mechanically. They apply only to systems strong enough to talk about whole-number arithmetic; simpler systems, such as the theory of real numbers with addition and multiplication alone, can be complete. And the undecidable statement is undecidable relative to a particular system, not absolutely beyond human knowledge.

## How the Trick Works

The proof is a feat of construction. Its central idea is that arithmetic can talk about itself.

Gödel first assigned a number to every symbol of the formal system. Then, using the fact that every whole number factors uniquely into primes, he assigned a unique number to every string of symbols, and to every sequence of strings, by building it from powers of primes with the symbol numbers as exponents. Every formula, and every proof, became a single large whole number, now called its Gödel number. Given the number, you can recover the formula or proof, and vice versa.

Under this coding, statements about formulas become statements about numbers. "This sequence of formulas is a valid proof of that formula" becomes a numerical relationship between two Gödel numbers, one that can be checked by arithmetic. Gödel showed, through a long and careful series of definitions, that this relationship can be expressed by a formula of arithmetic itself. The system can, in a precise sense, talk about what it can and cannot prove.

Then came the decisive step. Using a technique closely related to Cantor's diagonal argument, Gödel constructed a formula that, when decoded, asserts that the formula with a certain Gödel number is not provable, where that Gödel number is the number of the very formula doing the asserting. In plain words, the formula says, "I am not provable."

Now ask whether the system can prove it. If it could, the system would prove a statement that says it is not provable, so the system would be proving something false, which a consistent system of the right kind cannot do. So, if the system is consistent, the formula is not provable. But that is exactly what it says. So the formula is true, and unprovable. Gödel actually needed a slightly stronger assumption than plain consistency to show the negation is also unprovable, a gap that J. Barkley Rosser closed a few years later with a cleverer sentence.

The second theorem follows by formalizing this very argument inside the system. The reasoning "if the system is consistent, then the Gödel sentence is not provable" can itself be carried out within the system. If the system could also prove its own consistency, it would then prove the Gödel sentence, which we know it cannot. So it cannot prove its own consistency.

The parallel with the ancient liar paradox, "this sentence is false," is obvious, and Gödel acknowledged it. But the liar leads to contradiction because truth cannot be defined within a language in that way. Gödel's sentence uses provability instead, which can be defined within arithmetic, and the result is not a contradiction but an incompleteness.

## Princeton

The theorem made Gödel famous among logicians, and in the 1930s he visited the Institute for Advanced Study in Princeton several times. In the same decade he suffered episodes of severe depression and spent time in sanatoriums. He also proved, in 1938 and 1940, that the axiom of choice and Cantor's continuum hypothesis are consistent with the standard axioms of set theory, a second major result.

After Austria was absorbed into Nazi Germany in 1938, Gödel's situation became precarious. He was not Jewish, but he had associated with Jewish members of the Vienna Circle, he lost his university position under the new regulations, and he faced the possibility of military service. In 1940 he and his wife Adele left Europe by an unusual route, crossing Russia on the Trans-Siberian Railway, sailing from Japan, and then travelling across the United States to Princeton. He remained at the Institute for the rest of his life.

There he formed a close friendship with Albert Einstein. The two were seen walking home together from the Institute almost daily, deep in conversation, a pairing that puzzled observers since their temperaments were so different. Einstein reportedly said late in his life that he went to his office largely for the privilege of walking home with Gödel. In 1949, Gödel offered a gift for Einstein's seventieth birthday: new solutions to the equations of general relativity describing a rotating universe in which, in principle, a traveller could journey into the past.

When Gödel applied for American citizenship in 1947, Einstein and the economist Oskar Morgenstern accompanied him to his hearing. According to Morgenstern's later account, Gödel had studied the Constitution carefully and believed he had found a logical flaw that would allow the country to become a dictatorship, and his friends spent the journey trying to keep him from raising it with the judge.

## The Last Years

Gödel's later work turned increasingly to philosophy. He believed that the incompleteness theorems, rather than limiting mathematics, showed that the human mind grasps mathematical truths that no fixed mechanical system can capture, though he recognized this conclusion was not a strict consequence of the theorems. His anxieties deepened with age. He feared being poisoned and would eat only food prepared by his wife. When Adele was hospitalized in the late 1970s and could no longer cook for him, he stopped eating. He died in Princeton in January 1978, of malnutrition.

Few mathematical results have been so widely invoked outside mathematics, or so often misread. The incompleteness theorems do not say that mathematics is uncertain, that truth is relative, or that every system is self-contradictory. They say something more precise and more interesting: that any consistent formal system of a certain strength leaves some truths beyond its reach, and cannot vouch for its own reliability. The young man at the round table in Königsberg had found a sentence that talks about itself, and it told mathematicians something about their subject that no one had wanted to hear.

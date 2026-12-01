# Solving an Equation the Way al-Khwarizmi Did

Here is a problem from early ninth-century Baghdad, stated in the words its author would have used, more or less: a square and ten of its roots are equal to thirty-nine dirhams. What is the square? A modern student would write x² + 10x = 39 and reach for the quadratic formula. The man who posed it, Muhammad ibn Musa al-Khwarizmi, had no x, no superscript two, no plus sign, and no equals sign. He had words, a few numbers, and a drawing. With those he solved the problem, explained why his solution was right, and in the process wrote the book that gave algebra its name.

This walkthrough follows al-Khwarizmi's method step by step, because the best way to understand what he accomplished is to do the mathematics his way, feeling the constraints he worked under.

## The Man and the Book

Al-Khwarizmi's name suggests a family origin in Khwarazm, the region around the delta of the Amu Darya south of the Aral Sea, but he worked in Baghdad during the reign of the caliph al-Ma'mun in the first half of the ninth century. He was associated with the House of Wisdom, the scholarly institution and library connected with the court, where translators were rendering Greek, Persian, and Sanskrit works into Arabic. Al-Khwarizmi wrote on astronomy, producing a set of astronomical tables; on geography, revising Ptolemy's coordinates for places in the known world; and on arithmetic with the Indian numerals, in a book whose Latin translation turned his name into the word algorithm.

His algebra was titled something like The Compendious Book on Calculation by Completion and Balancing. The Arabic word for completion, al-jabr, became the name of the whole discipline. In the introduction, he says that the caliph had encouraged him to write a short work on calculation that people would need in their everyday affairs: inheritances, legacies, partitions, lawsuits, trade, the measurement of land, and the digging of canals. That is a fair description of the book's contents. A large part of it consists of practical problems, especially the division of estates under Islamic inheritance law, which can require surprisingly intricate arithmetic.

## The Vocabulary

Al-Khwarizmi worked with three kinds of quantity. There was the root, the unknown quantity we would call x. There was the square, which was the root multiplied by itself. And there was the simple number, which he usually expressed in dirhams, a unit of currency, simply to give it a name. Everything in the first part of the book is a relationship among these three.

Every problem is stated in words. A square and ten roots equal thirty-nine dirhams. Five squares equal eighty dirhams. Squares and twenty-one dirhams equal ten roots. Numbers were written out or given with numerals in later copies, but the operations and the unknown were never symbols. Historians call this rhetorical algebra, and it remained the norm for centuries after him.

Crucially, al-Khwarizmi did not use negative numbers or zero as quantities that could stand on one side of an equation. Every term had to be a positive amount of something. That restriction forced a classification. If you cannot move everything to one side and set it equal to zero, as we do, then x² + 10x = 39 and x² + 21 = 10x are genuinely different kinds of problem, because the terms sit on different sides.

## Six Kinds of Problem

Given only squares, roots, and numbers, all positive, al-Khwarizmi showed that every problem of the first and second degree could be reduced to one of six standard forms. Three were simple: squares equal roots, squares equal numbers, and roots equal numbers. Three were compound: squares and roots equal numbers; squares and numbers equal roots; and roots and numbers equal squares.

The two operations in the book's title are the tools for getting there. Completion, al-jabr, means removing a subtracted quantity by adding it to both sides. If a problem says that ten roots minus two squares equal some number, you add two squares to each side, and the subtraction disappears. Balancing, al-muqabala, means cancelling like terms that appear on both sides: if there are squares on the left and squares on the right, you take the smaller amount away from both. After completing and balancing, and dividing so that there is exactly one square, the problem falls into one of the six forms.

This is a strikingly modern idea. It treats the equation as an object to be transformed according to rules that preserve its truth, and it proposes a complete classification of the possible cases. That is the step that turns a collection of solved problems into a discipline.

## Walking Through the Square and Ten Roots

Now take the example. A square and ten roots equal thirty-nine dirhams. This is the first of the compound forms: squares and roots equal numbers.

Al-Khwarizmi gives a rule. Halve the number of roots, which gives five. Multiply this by itself, which gives twenty-five. Add this to thirty-nine, which gives sixty-four. Take the root of that, which is eight. Subtract from it half the number of roots, five, and three remains. That is the root you want, and the square is nine.

Check it in modern form: three squared is nine, ten times three is thirty, and nine plus thirty is thirty-nine. The rule works. If you write it out symbolically, it is the quadratic formula for this case, with the negative solution discarded, since al-Khwarizmi would not have recognized negative thirteen as an answer.

But a rule alone could be memorized without being understood, and al-Khwarizmi did not stop there. He gave a geometric demonstration, which is where the procedure becomes transparent.

## The Picture Behind the Rule

Draw a square and call its side the root. Its area is the square. Now you need to add ten roots, which means ten rectangles, each with one side equal to the root and the other side equal to one. Al-Khwarizmi's second, cleaner demonstration splits the ten roots into two equal parts of five roots each. Attach one five-by-root rectangle to the right side of the square and the other along the bottom. The figure now looks like a large square with a small square missing from its lower right corner.

The area of this L-shaped figure is the square plus ten roots, which you have been told equals thirty-nine. The missing corner is a square whose sides are both five, so its area is twenty-five. Fill it in. Now you have a complete large square, with area thirty-nine plus twenty-five, or sixty-four. Its side must therefore be eight. But that side is made of the original root plus the five-unit width of the attached rectangle. So the root is eight minus five, which is three.

That is completing the square in the most literal possible sense. Every step in the verbal rule corresponds to an action on the figure: halving the roots is splitting the rectangles into two pieces; squaring the half is computing the missing corner; adding is filling it in; taking the root is finding the side of the big square; subtracting the half is removing the rectangle's width. The demonstration does not depend on the specific numbers, so it shows why the rule works for any problem of this form.

Al-Khwarizmi gave similar justifications for the other compound forms. The form in which squares and numbers equal roots is the most interesting, because it can have two positive solutions, and he noted this, along with the condition under which there is no solution at all: when the square of half the roots is less than the number. He stated that in that case the problem is impossible. Again, this is a recognizably general observation about a whole class of equations.

## Beyond the Six Forms

After the classification and its proofs, the book moves on. There is a section on multiplying expressions involving roots and numbers, essentially the rules for expanding products like ten minus a root times ten minus a root, with careful attention to how subtracted terms combine. There is a collection of worked problems that reduce to the standard forms, many of them of the type: divide ten into two parts such that some condition holds. There is a short section on mensuration, giving rules for areas and volumes. And then comes the long treatment of inheritances, which takes up a substantial share of the whole work and shows clearly why a Baghdad official might need to solve equations.

## Why It Mattered

Algebraic problem-solving was not new. Babylonian scribes had solved quadratic problems two and a half thousand years earlier, Greek geometers had handled equivalent problems in the language of areas, and Indian mathematicians had developed rules for equations of the second degree. Diophantus of Alexandria had even used a kind of abbreviated notation. So what was new in al-Khwarizmi?

Two things stand out. The first is the systematic, exhaustive treatment: a small set of standard forms, a procedure for reducing any problem to one of them, and a justified method for solving each. The second is that algebra emerges in his book as a subject in its own right, concerned with the relationships between kinds of quantity rather than with any particular geometric figure or commercial transaction, even though it serves both.

The book was translated into Latin in the twelfth century, once by Robert of Chester and again by Gerard of Cremona, and its terms entered European mathematics. Later Arabic-writing mathematicians, from Abu Kamil shortly after al-Khwarizmi to Omar Khayyam, who classified and solved cubic equations geometrically, extended the subject much further. Symbolic notation arrived only slowly, over the following centuries, and it is easy to forget how much could be done without it.

Solving a square and ten roots the long way, with words and a sketch, is slower than writing a formula. It is also, for anyone who has only ever memorized the formula, a small revelation. The formula has a shape, and the shape is a square with a missing corner, waiting to be filled.

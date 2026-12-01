# Refactoring in Small, Safe Steps

The function is called `process`, and it is about three hundred lines long. It takes an order, looks up the customer, applies discounts, calculates tax for several regions, decides whether the order qualifies for free shipping, formats a confirmation email, and writes a row to the database. Somewhere in the middle, a variable named `temp2` is assigned four different meanings at four different points. A developer has been asked to add support for a new kind of discount, and they are staring at the screen trying to figure out where, in all of this, the new logic should go.

There are two broad ways to proceed. One is to find a spot that looks roughly right, wedge in another conditional, test it by hand, and move on, leaving the function at three hundred and twenty lines and slightly harder to understand than before. The other is to improve the structure of the function first, until there is an obvious and clean place for the new discount, and then add it. The second approach is refactoring, and it is less a single technique than a discipline for changing code without breaking it.

## What Refactoring Is and Is Not

The word gets used loosely, often to mean any cleanup or even a substantial redesign. The narrower and more useful definition, popularized by Martin Fowler's book on the subject at the end of the 1990s, is a change to the internal structure of code that does not change its observable behavior. A refactoring makes code easier to understand and cheaper to modify while leaving what it does exactly the same.

The emphasis on unchanged behavior is what makes refactoring safe. If you are only restructuring, then any change in behavior is by definition a mistake, and you can detect it. If you mix restructuring with new features or bug fixes in the same change, you lose that clarity: when a test fails, you cannot tell whether you broke something or deliberately changed it. Experienced practitioners talk about wearing two hats, one for refactoring and one for adding functionality, and they switch hats deliberately rather than wearing both at once.

The other defining feature is scale. A refactoring is made of very small steps, each of which leaves the code in a working state. Rename a variable. Extract a few lines into a function. Move a function to a different module. Each step is so small that it is almost impossible to get wrong, and if something does go wrong, the mistake is confined to a few lines changed in the last minute or two. Large restructurings happen as a long sequence of these tiny moves rather than as a single leap.

## First, a Safety Net

Before touching the `process` function, the developer needs a way to know whether they have changed its behavior. In a well-tested codebase, the existing tests serve this purpose. In the far more common situation where the function has few or no tests, the first step is to write some.

These are not ordinary tests that check whether the code is correct. Michael Feathers, in his book on working with legacy code, called them characterization tests: tests that record what the code currently does, whatever that happens to be. You feed the function a variety of inputs, observe the outputs, and write assertions that pin those outputs in place. If one of them looks like a bug, you note it but do not fix it yet. The goal is a net that will catch any change in behavior during the refactoring, not an assessment of whether the behavior is right.

Writing these tests is often the hardest part, because legacy code tends to be tangled up with things that are awkward to test: the database, the email system, the current time. Here the developer may need to make a few careful, minimal changes to create what Feathers called seams, places where a dependency can be swapped for a test double without altering the code's logic. Passing the email sender in as a parameter rather than constructing it deep inside the function is a typical example. These first changes are made without a safety net, so they are kept as small and mechanical as possible.

## The Moves

With tests in place, the actual refactoring begins, and it proceeds through moves that have become standard enough to have names.

The most common is extracting a function. The developer finds the block of lines that calculates tax, moves it into a new function called `calculateTax`, and replaces the original block with a call to it. They run the tests. Everything passes. They commit. Then they do the same with the shipping decision, the email formatting, the database write. Each extraction makes `process` shorter and turns an anonymous block of code into a named concept. After a handful of these, the main function begins to read like a summary of what it does: look up the customer, apply discounts, calculate tax, decide shipping, save, notify.

Renaming is the next workhorse. That variable `temp2`, which meant four different things, is split into four variables with four honest names. A function called `doCalc` becomes `subtotalBeforeDiscounts`. These changes are trivial to make, especially with modern editors that rename every reference automatically, and they often deliver more clarity per minute than anything else. Code that reads well is code whose names tell the truth.

As the structure emerges, larger patterns become visible. Perhaps the discount logic turns out to be a long chain of conditionals, each checking the type of discount and applying a different rule. That is a sign that each discount type might deserve its own small object with a common interface, so that adding a new kind of discount means adding a new object rather than another branch in a growing chain. This change, sometimes called replacing a conditional with polymorphism, is larger than a rename, but it too can be done in steps: introduce the interface, move one branch at a time into its own class, run the tests after each move.

## Changing Things Other Code Depends On

Some refactorings touch interfaces that other parts of the system rely on, and these need a gentler approach. Suppose the developer wants to change the signature of a widely used function. Changing the signature and every caller in one step would produce a large, risky change. Instead, many teams use a technique sometimes called parallel change or expand and contract.

First, add the new version of the function alongside the old one, and have the old one delegate to the new. Nothing breaks, because every existing caller still works. Then migrate callers one at a time, or in small batches, to the new version, running tests after each batch. Finally, when no callers remain, delete the old version. At every point along the way the system works, and the change can be paused, reviewed, or deployed partway through. The same pattern applies to database schemas, message formats, and public interfaces, wherever two parts of a system must change in coordination without an outage in between.

## When to Do It

A common mistake is to treat refactoring as a separate project, a large block of time set aside to clean up the codebase. Such projects are hard to justify to people who do not see the code, hard to scope, and prone to drift into redesigns. More often, refactoring works best woven into ordinary feature work.

The principle can be stated simply: before making a change, restructure the code so that the change becomes easy, and then make the easy change. The developer adding a new discount type does not need to clean up all three hundred lines of `process`. They need to clean up enough that the discount logic is isolated and the new type can be added cleanly. The rest of the function can wait for whoever next has a reason to touch it. Over time, the parts of the codebase that change most often get cleaned up most often, which is exactly where cleanliness pays off.

There are also times not to refactor. Code that works, is rarely touched, and is not in the way of anything does not need to be improved, however ugly it looks. Code that is about to be deleted or replaced is not worth polishing. And a refactoring without a safety net is a gamble. If the tests cannot be written, the changes must be smaller and more mechanical still, relying on automated tools and careful review rather than on confidence.

In our example, the developer ends the day with a `process` function about forty lines long, a dozen small, well-named helpers, a set of discount classes, and one new discount type that took perhaps fifteen minutes to add once the structure was in place. The total time spent was longer than wedging in another conditional would have taken. The next person who needs to add a discount, though, will find the place for it immediately, and so will the person after that.

# How Auctions Work and Why Their Rules Matter

At a livestock sale barn in a small farming town, the auctioneer's chant runs so fast that newcomers cannot follow it. A steer is led into the ring, the price climbs in a blur of numbers, a buyer near the rail lifts a finger or tips his hat, and within half a minute the animal is sold and the next one is coming through the gate. Across the world, in a flower auction hall in the Netherlands, the process runs backward: a large clock face shows a price that starts high and ticks downward, and the first buyer to press a button claims the lot. Meanwhile, governments sell rights to radio spectrum through elaborate computerized rounds that can last weeks, and advertising slots beside search results are auctioned automatically, in fractions of a second, every time someone types a query.

All of these are auctions, and they are far from interchangeable. The rules of an auction shape how people bid, who wins, what they pay, and how much the seller receives. Over the past several decades, auction design has grown from a corner of economic theory into a practical engineering discipline, and the basic types are worth knowing.

## The Four Classic Formats

Most auctions are variations on four basic formats.

The English auction, or open ascending auction, is the one most people picture. The price starts low and rises as bidders compete, and the last bidder standing wins at the price of the final bid. Art and antique auctions, charity sales, and livestock rings mostly work this way. Its defining feature is transparency: every bidder sees every bid and can respond.

The Dutch auction, or open descending auction, runs in reverse. A price starts high and falls until someone accepts it. The first person to claim the lot wins and pays the current price. The Dutch flower auctions are the classic example, and the format is well suited to selling large numbers of perishable lots quickly, since each sale ends the moment anyone bids.

The first-price sealed-bid auction asks every bidder to submit a single bid privately, without seeing anyone else's. The highest bid wins and the winner pays what she bid. Government procurement contracts often run this way, with the lowest bid winning in a reverse auction, as do many sales of property and mineral rights.

The second-price sealed-bid auction is the same except that the winner pays the second-highest bid rather than her own. It sounds odd and was relatively rare in practice for a long time, but it has remarkable theoretical properties, and versions of it underlie much of modern online advertising.

## Bidding Strategy: Truth and Shading

The differences between formats become clear when you think about what a bidder should do in each.

In a second-price sealed-bid auction, the best strategy is simply to bid exactly what the item is worth to you. If you bid less, you risk losing to someone whose bid falls between your bid and your true value, a lot you would have been happy to win at their price. If you bid more, you risk winning at a price above your value. Since what you pay is set by someone else's bid, not yours, there is no benefit to shading. Truthful bidding is optimal regardless of what anyone else does. The economist William Vickrey showed this in 1961, and the format is often called a Vickrey auction in his honor. He shared the Nobel Prize in 1996, though he died just days after the announcement.

An English auction works much the same way in practice. A bidder should stay in until the price reaches her value and then drop out. The winner is the bidder who values the item most, and she pays roughly the value of the second-highest bidder, at which point that bidder dropped out. The English auction and the second-price auction therefore produce similar outcomes, although the open format may reveal information as bidding unfolds.

A first-price sealed-bid auction is different. Bidding your true value guarantees that if you win, you gain nothing, since you pay exactly what the item is worth to you. So bidders shade their bids below their values, trying to win while leaving some surplus for themselves. How much to shade is a delicate calculation that depends on how many others are bidding and how much they are likely to value the item. The Dutch auction turns out to be strategically identical: a bidder watching the price fall must decide in advance at what point to claim the lot, which is the same as choosing a sealed bid.

## The Surprising Equivalence

Here is one of the most surprising results in the theory. Under certain conditions, notably that bidders are risk-neutral, that their values are independent of each other, and that they bid rationally, all four formats yield the same expected revenue for the seller. Bidders in first-price auctions shade their bids, but they shade them by just enough that the expected payment equals what the winner would have paid in a second-price auction. This result, known as revenue equivalence, was developed from Vickrey's work and generalized by later theorists.

Like many elegant theorems, its value lies partly in showing which assumptions matter when they fail. If bidders are risk averse, first-price auctions tend to raise more revenue, because nervous bidders shade less to reduce their chance of losing. If bidders' values are correlated, as when the item has a common underlying value that everyone is trying to estimate, open ascending auctions often raise more, because the bidding reveals information that reassures bidders. If bidders can collude, some formats are far more vulnerable than others. The real lesson of revenue equivalence is that design choices matter precisely in the places where the simple assumptions break down.

## The Winner's Curse

When the item has a common value that bidders estimate with error, an auction contains a trap. Consider oil companies bidding for the right to drill a tract of seabed. The oil underneath is worth the same to all of them, but each has only an imperfect estimate based on its own geological surveys. Some estimates will be too high and some too low. The company with the most optimistic estimate tends to bid highest and win. But the most optimistic estimate is likely to be an overestimate. Winning is itself bad news about the value of what you won.

This is the winner's curse. Petroleum engineers wrote about it in the early 1970s after observing that companies winning offshore lease auctions in the Gulf of Mexico seemed to earn disappointing returns. Rational bidders correct for it by bidding below their estimates, the more so the more competitors there are. Experiments in which participants bid for a jar of coins of unknown value have repeatedly shown that people who do not make this correction tend to overpay. The winner's curse also explains why sellers of common-value items benefit from releasing information, such as independent survey results, that reduce bidders' uncertainty and therefore their need to shade.

## Designing Auctions for Real Problems

Auction design became a serious practical field in the 1990s when governments began selling licenses to use radio spectrum for mobile telephone service. These were complicated problems. Licenses covered many regions and frequency bands, and a license was often worth much more to a company if it could also win the neighboring regions or complementary bands. Selling each license separately in sequence could leave bidders unable to assemble the packages they needed.

Paul Milgrom and Robert Wilson, economists at Stanford, helped design the simultaneous multiple-round auction, used by the United States Federal Communications Commission from 1994, in which many licenses are sold at once in rounds of ascending bids, allowing bidders to shift their attention as prices develop. The format was copied around the world. Some European spectrum auctions around 2000 raised enormous sums, while others raised much less than expected, and economists who studied them, such as Paul Klemperer, argued that the differences were driven partly by design details that affected how many serious bidders entered and whether they could collude. Milgrom and Wilson received the Nobel Prize in 2020.

Online advertising became another major application. When a search engine displays advertisements beside its results, the slots are allocated by automated auctions run in fractions of a second. The early designs were variations on second-price auctions adapted for multiple slots of different value, and they have been modified repeatedly as companies have learned how bidders actually behave.

Auction ideas have also been applied to problems that look nothing like a sale. Market design economists, Alvin Roth prominent among them, have built systems for matching medical residents to hospitals and students to schools, and for arranging chains of kidney exchanges among incompatible donor-patient pairs. These are not auctions in the usual sense, since no money changes hands, but they share the core insight that the rules of a market determine its outcomes, and that rules can be engineered.

## The Ring Again

Back at the sale barn, none of this theory is visible. The auctioneer chants, the buyers nod, and the steers go out through the gate. But the format has been tuned by long experience to suit the setting: it is fast, transparent, and familiar, and it ensures that each animal goes to whoever values it most, at a price that the second most eager buyer would almost have paid. The Dutch flower hall's falling clock is tuned to a different problem, selling vast numbers of perishable lots before they wilt. Each auction is a small machine for discovering a price, and the people who use them, whether they know the theory or not, have usually found a design that fits the thing being sold.

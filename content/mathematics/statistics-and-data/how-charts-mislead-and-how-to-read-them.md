# How Charts Mislead and How to Read Them

A bar chart on a television news broadcast shows two bars side by side: last year's figure for some government program and this year's. The second bar towers over the first, nearly three times its height. The narrator describes a dramatic increase. Look at the left edge of the chart, though, and the vertical axis does not start at zero. It starts just below the smaller value, so that a modest increase of a few percent fills most of the frame. Nothing in the chart is false. Every number is accurate. And the visual impression it leaves is wildly wrong.

Charts are persuasive because they are fast. The eye takes in a shape before the mind reads a label, and the shape is what people remember. That makes charts one of the most efficient ways to convey a true pattern and one of the most efficient ways to convey a false one. Most misleading charts are not lies in the strict sense. They are honest numbers arranged in a way that exploits how human perception works. Learning to read them critically is mostly a matter of knowing the common tricks and the questions that expose them.

## The Truncated Axis

The cropped baseline is the most familiar technique and the one with the most nuanced rules.

For bar charts, the length of the bar is the quantity. A reader's eye compares lengths, and if the bars start at some arbitrary point above zero, the ratio of their lengths no longer matches the ratio of the values. A bar representing 52 and one representing 50, drawn from a baseline of 48, will look like one is double the other. For this reason, bar charts should almost always start at zero.

Line charts are different. A line chart encodes values by position, not length, and its purpose is often to show change and variation over time. Forcing a line chart of, say, a patient's body temperature to start at zero would flatten every meaningful fluctuation into a straight line near the top of the frame. Choosing an axis range that fits the data is reasonable for a line chart. The question is whether the range has been chosen to reveal the variation that matters or to exaggerate variation that does not. A stock price chart that zooms in on a single afternoon will make ordinary fluctuations look like a crash.

The reader's defense is simple: look at the axis labels before looking at the shape. Ask what a change of one gridline actually represents, and whether that amount is large or small in context.

## Scale Games

The axis can mislead in other ways besides its starting point.

Two quantities plotted on the same chart with separate vertical axes, one on the left and one on the right, can be made to appear correlated, uncorrelated, or inversely related simply by adjusting the two scales. Dual-axis charts are sometimes useful, but the visual crossing points and parallel movements they show are often artifacts of arbitrary choices. If the relationship between two series matters, a scatter plot of one against the other is usually more honest.

Logarithmic scales, in which each gridline represents a multiplication rather than an addition, are invaluable for data spanning many orders of magnitude, such as the growth of an epidemic or the prices of assets over a century. On a log scale, steady percentage growth appears as a straight line, which is exactly what one often wants to see. But readers unfamiliar with logarithmic axes may read a line that is flattening as a sign that things are getting better, when the underlying quantity is still growing rapidly. A chart that uses a log scale without clearly saying so is setting a trap.

Irregular intervals on the horizontal axis can also distort trends. If the first few points are a decade apart and the last few are a year apart, but they are spaced evenly on the page, the slope of the line becomes meaningless.

## Area and the Third Dimension

When a chart represents quantities with pictures, such as icons of houses, bags of money, or barrels of oil, sized according to the values, a subtle problem arises. If the designer doubles the height of an icon to represent a doubled value, the width usually doubles too, to keep the proportions, and the area quadruples. The eye responds to area, so the larger value looks four times as big. If the icon is drawn to look three-dimensional, the implied volume increases eightfold. This effect was well known to the critics of statistical graphics long before the computer era; the statistician and designer Edward Tufte later gave it a name, the lie factor, defined as the ratio of the size of an effect shown in the graphic to the size of the effect in the data.

Three-dimensional effects added to ordinary bar and pie charts create similar problems. A tilted pie chart makes the slices in front look larger than slices of equal size at the back. A bar chart drawn with perspective makes it hard to tell where the top of each bar actually falls against the axis. The added depth carries no information and actively interferes with reading the values. Almost every guide to good visualization recommends against it.

## What Was Left Out

Some of the most effective ways to mislead with a chart involve not how the data are drawn but which data are included.

Cherry-picked time windows are the classic case. Any series that fluctuates contains periods of rising and falling. Start a chart at a peak and the trend looks downward; start it at a trough and the trend looks upward. Long-run trends in noisy data, such as climate, crime, or financial markets, can be made to appear to reverse by choosing a short window that happens to run against them. The defense is to ask what the chart would look like with a longer time span, and why the designer chose the start and end points they did.

Absolute numbers shown without context are another. A chart showing that the number of crimes in a city rose over a decade may simply reflect that the population grew. A chart showing that more accidents involve red cars may reflect that there are more red cars. Rates and proportions, per person, per mile driven, per vehicle registered, are usually the meaningful quantities, and a chart of raw counts may answer a question nobody should be asking.

Missing uncertainty is subtler. A line chart of survey results that shows each month's estimate as a precise point can make random sampling noise look like meaningful movement. When the estimates come with a margin of error of several points, a one-point change from month to month is not news. Charts that show error bars or shaded bands of uncertainty are less dramatic and more honest.

## Color and Emphasis

Color encodes meaning whether the designer intends it to or not. Red reads as danger or loss in many cultures, green as safety or gain. A map shaded in a ramp from pale to dark invites the reader to see dark regions as "more," which is appropriate for a quantity like population density but misleading if the darkest color has been assigned to a category with no natural order.

Maps carry a particular distortion of their own. A map of election results shaded by geographic area gives visual weight to land rather than to people, so a large, sparsely populated region looks more important than a small, dense one. Cartograms, which resize regions according to population or some other quantity, are one remedy; maps that show results as dots or symbols scaled to the number of voters are another. Each is a choice about what the map should emphasize, and each tells a somewhat different visual story about the same votes.

Highlighting a single line in a bright color and graying out the others is a legitimate technique for directing attention, but it also directs interpretation. It is worth asking what the grayed-out lines show, and whether they tell a different story.

## A Short Checklist

Reading a chart well becomes a habit with practice. A few questions catch most problems. What exactly is being measured, and in what units? Where does each axis start and end, and is either scale logarithmic? Are these raw counts or rates, and which would be more meaningful? What time period is shown, and how might a longer or shorter one change the picture? Are areas or volumes being used to represent quantities that should be compared by length? Is there any indication of uncertainty? Who made the chart, and what were they hoping you would conclude?

None of these questions requires any mathematics beyond what most people learned in school. They require only the discipline to read the labels before reacting to the shape. Good charts reward that discipline by holding up under scrutiny. Misleading ones tend to fall apart the moment someone asks where the axis begins.

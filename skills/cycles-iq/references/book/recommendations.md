# My recommendations: how I apply it in financial markets

*From the book, chapter "My recommendations: how I apply it in financial markets". source-hash 912a50ee2851*

## In short
The author's fourteen rules in order of use. They make a decision measurable but do not make it.

## Rules
1. End the data at the moment of the decision: never measure on data that holds the turn to project.
2. More data is not better by default: start with about 1,200 bars (three repetitions of the longest cycle to detect, up to 400 bars) and add history if the spectrum shows no clear peaks. To project, take the phase from the last three to four repetitions of the cycle found and keep the length.
3. Move the window's start to a major top or low nearby, also when adding history: the exact bar count does not matter. An automated scan keeps 1,200 bars.

*Why: the book, "Before the scan".*

4. Take the peak that stands out by shape: sharp for its length, shoulders down on the floor, standing alone. A flat plateau or no clear peak, even with more history, means no analysis.
5. Filter first: drop a cycle with a Bartels score below about 50. Above 70 it has strong statistical backing, but no score says whether a cycle can be trusted.
6. The dominant cycle is the cycle ranked first, unless its Stability Score is below 0.4. Then take the next ranked cycle that holds steady.
7. Test a calendar effect first: run the Bartels test on its calendar period, with the same thresholds, on all data and on split periods. If the date is not backed, measure the present phase instead.

*Why: the book, "Which cycle to trust".*

8. Set an indicator's main length to half the dominant cycle, and halve again for each further length. If fixed bands do not fit, take them from the indicator's last two cycles.

*Why: the book, "Use the length".*

9. For whether a turn is due, pick no single cycle and no composite: let every steady cycle vote and read the Cycle Consensus Score. A loud score is the condition, and the trigger is price: the cyclic RSI line coming back inside its band.

*Why: the book, "When the cycles agree".*

10. Cycles give a window in time for a turn, never a price projection or target.
11. A projection, of one cycle or a composite, holds for its next turning point only. After every turn and at every decision date, scan and measure the phase again.
12. A touch of one cyclic channel's band means nothing alone. When the floors of the short, medium and long channels draw together and price presses into them, the probability of a low rises.

*Why: the book, "Project".*

13. Write every call down beforehand: the cycle, the time window of its turn, the date and what counts as a hit. Afterward score it, and leave no call out.
14. Do not use cycles on currency markets (Forex): they fail there more often, even when the score is loud.

*Why: the book, "Keep the record".*

## Reading the numbers
- Stability Score: 0.5 and above, steady enough to project. 0.4 to 0.5, use with care and seek confirmation. Below 0.4, leave it alone. *Why: the book, "Which cycle to trust".*
- Cycle Consensus Score: within plus or minus 20, quiet, the trend likely continues. Beyond it the score is loud, but the author's bar for attention sits far above: above 60, better around 80. A loud negative score says the cycles' tops are here or behind, a loud positive score the same of their lows. Against price: if price has not turned yet, a turn is forming. If price already moves with the score, it confirms that move and announces no new turn. *Why: the book, "When the cycles agree".*

## Warnings
- The rules stop where a position begins: no advice on holding, exits or position size. *Why: the book, the opening of the chapter.*
- Cyclic RSI: check whether the tool asks for the full cycle length or half.

## Read in the book
- "Before the scan", "Which cycle to trust", "Use the length", "When the cycles agree", "Project", "Keep the record": the reasons for the rules.
- "Three rules on one evening": a live example of the rules.
- "Understand the rhythm": what the rules cannot hand over.

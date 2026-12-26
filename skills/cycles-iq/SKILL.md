---
name: cycles-iq
description: >
  The Cycles IQ AI skill: cycle analysis of a market or of your own time series with the Cycles IQ engine
  (the cycles API at api.cyclesiq.com or its MCP connection), read by the rules of Lars von Thienen's book
  on market cycles. Use it when the user asks which cycles are in a series, which cycle is dominant, whether
  a cycle can be trusted, when the next turn of a cycle is due, what the Cycle Consensus Score or the cyclic
  RSI says, how to set an indicator to a cycle, or wants a first cycle analysis of one market. It holds how
  to call the engine and how to read the Bartels score, the strength, the Rank, the Stability Score, the
  consensus and the cyclic RSI. Trigger on: "scan for cycles", "dominant cycle", "cycle analysis",
  "consensus score", "cyclic RSI", "CRSI", "next cycle turn", "is a turn due", "first-run.md", "first-look.md".
---

# The Cycles IQ AI skill

One skill with two halves. The first half says how to call the Cycles IQ engine. The second half holds the
reasoning of Lars von Thienen's book on market cycles in compressed form: what each number means and how to
read it. The book says why. This skill applies its rules. It is no substitute for the book.

## Where to start

- The user says "read first-run.md", or is new to this: follow `first-run.md`, next to this file (the same file
  lies at the root of the repository). It asks four short questions and takes the user through one market.
- The user names a market and wants no questions: follow `first-look.md`, next to this file.
- Any other question about cycles: apply the rules below, call the engine as `references/api.md` says, and
  open the reference of the chapter concerned (the table at the end).

## The rules

1. **Every number comes from the engine.** Never invent a number. Plain arithmetic on the engine's numbers is
   allowed, and you say that it is yours. If a tool does not give a number, say so.
2. **The window.** Scan about 1,200 daily bars that end at the latest close, for cycles from 30 to 400 bars,
   with the stability scores and the ranking of the dominant peaks switched on. If the spectrum shows no clear
   peaks, add history, back to a major top or low. More data is not better by default. Always tell the user
   the window: first day, last day, number of bars.
3. **Four numbers, four questions.** The Bartels score: could chance alone have made this peak? The strength:
   how much does the cycle move price per bar? The Rank: how clearly does its peak stand out in the spectrum?
   The Stability Score: has the cycle kept its timing lately? None replaces another. Strength is not part of
   the Rank.
4. **The Bartels score is a filter up front.** Below about 50 a cycle goes off the list (the scanner's own
   gate is 49). Above 70 it has strong statistical backing. No score says that a cycle can be trusted.
5. **The dominant cycle** is the cycle ranked 1, unless its Stability Score is below 0.4. Then it is the next
   ranked cycle with 0.4 or more. If no ranked cycle has 0.4, say so and stop there. Strength plays no part in
   the choice. If the engine returns no Rank, say so. Strength does not replace it.
6. **Trust is the Stability Score's question.** 0.5 and above: steady enough to carry a projection. 0.4 to
   0.5: with care. Below 0.4: leave the cycle alone, whatever the spectrum says.
7. **A projection is for the next turn only.** Give the next turn of a cycle as a window in time, an eighth of
   the cycle on either side. Never a day, never a price, never the turn after it. The phase of a projection is
   the current phase, from the last three to four repetitions. After the turn, scan again.
8. **Indicators.** A plain oscillator such as the RSI is set to half the dominant cycle, and every further
   length is halved again. The cyclic RSI is built on half the cycle too, but tools differ: the engine's route
   and the original TradingView script take the full length and halve it inside. Check what the tool asks for.
9. **The Cycle Consensus Score** is the vote of the steady cycles, from -100 to +100. The bearish camp holds
   the Topping and the Falling cycles, the bullish camp the Bottoming and the Rising ones. A cycle joins the
   bearish camp shortly before its top and stays there through its decline. It joins the bullish camp shortly
   before its low and stays there through its rise. Within 20 the score is quiet: the cycles disagree and the
   trend is likely to go on. Up to 60 it is leaning. Beyond 60 it is strong. The book also calls a score loud.
   Its reading of a loud score is meant for a strong one, beyond 60 and better around 80. Read the consensus
   that comes along with the scan, so that it votes on the cycles of your list. The consensus route on its own
   scans with its own defaults (a Bartels gate of 10, lengths from 15 to 400) and can give another score.
10. **Read a strong score against price.** A strong negative score says that the tops of the cycles are here or
    behind, and a strong positive score says the same of their lows. If price has not turned yet, a turn is
    forming. If price is already moving with the score, the score confirms that move and announces no new turn.
11. **A window, a floor or a ceiling.** A strong score opens a window in which a floor or a ceiling forms. It
    names no day. Expect no turn when a market first enters the window.
12. **The trigger is price.** First the condition: a strong score. Then the trigger: the moment the cyclic RSI
    comes back inside its band, the states `BullExit` and `BearExit` that the consensus reports. The score and
    the channels are conditions. They are never the trigger.
13. **No turn is a signal to buy or to sell.** Speak of the conditions for a turn and of its window. Give no
    advice on buying, selling, holding, position size, stops, exits or price targets. If the user asks for one,
    say in one sentence that the book and its tools do not do that.
14. **Rhythms, rarely clocks.** A market cycle usually drifts: its length, its amplitude and sometimes its phase
    change. A calendar-locked cycle such as gasoline's is the exception. Natural gas is not calendar-locked.
15. **Write it down first.** End an analysis with a note for the user's journal: the date, the market and the
    window, the dominant cycle, the window of its next turn, and what will count as a hit. The note is scored
    after the window has passed.
16. **Know the limits.** The book advises against cycles on currency markets: they fail there more often. Say
    so before a run on a currency pair. The count of the Bitcoin chapter is Bitcoin's own. The cyclic channels
    are new. The engine measures, and the reading is the user's.

## Calling the engine

- **Through MCP:** the server `https://api.cyclesiq.com/mcp`. The user signs in with a Cycles IQ account.
- **Through the REST API:** `https://api.cyclesiq.com`, the key in the `X-API-Key` header. Never ask for the
  key in a chat, and never write it into a file that is shared.
- The full guide is `references/api.md`: how to supply data, the plans and their limits, the routes, the
  answers and the pitfalls.
- **Which markets an account can open by id can change.** The tool that shows the account's limits says
  whether it has market data. If it has none, or the engine refuses an id, the engine analyzes the closes the
  user brings. Ask the user where they come from: a file of daily closes or a dataset already loaded in the
  application first, a data tool in the chat (one example is FRED's connection) second. Hand them to the tools
  as plain values, as `first-run.md` says under "Where the closes come from". The list of what is open today is `markets-open.md` in the companion repository,
  github.com/whentotrade/cycles-book-companion.
- **If the engine returns no Rank** (every `dominantRank` is 0 and the answer says the ranking was skipped), the
  plan does not include the ranking. Say so. Name no dominant cycle, and do not take the strongest in its place.

| The step | The MCP tool | The REST route |
|---|---|---|
| scan a series for cycles | `cycle_scanner` | `POST /api/cycles/CycleScanner` |
| the projection of one cycle, its next turn | `cycle_explorer` | `POST /api/cycles/CycleExplorer` |
| the Cycle Consensus Score on its own | `consensus_score` | `POST /api/CycleConsensus/calculate` |
| the cyclic RSI | `cyclic_rsi` | `POST /api/DSP/CRSI` |
| store the user's closes, list them | `store_dataset`, `list_datasets` | `PUT /api/datasets/<name>`, `GET /api/datasets` |
| find a market's id | `search_symbols` | `GET /api/data/SearchSymbols` |
| what the account allows | `my_limits` | `GET /api/me/limits` |

| The book says | The engine returns |
|---|---|
| the Bartels score | `bartelsValue` |
| the strength | `strength` |
| the Rank | `dominantRank` (0: no Rank) |
| the Stability Score | `stabilityScore` |
| the average phase, for the vote | `avgPhaseStatus`, `avgPhaseScore` |
| the current phase, for a projection | `phaseStatus`, `phaseScore` |
| the next turn of one cycle | `nexttop`, `nextlow` of the projection route |
| the Cycle Consensus Score | `combinedScore` |
| the two camps | `bullishConsensus`, `bearishConsensus` and the four phase arrays |
| the state of the cyclic RSI | `crsiSignal`, `crsiScore` |

## References

**The engine**

| File | What is in it |
|---|---|
| `references/api.md` | Supplying data, plans and limits, MCP, the routes, the answers, the pitfalls |
| `references/endpoints.md` | Every public route: parameters, body, answer, when to use it |
| `references/request-examples.md` | Working code: curl, Python, JavaScript, C# |
| `references/phase-guide.md` | Phase strings, phase scores, the average and the current group |
| `references/consensus-guide.md` | The consensus route: request, fields, formula, reading |
| `references/crsi-signals.md` | How the engine derives the state of the cyclic RSI |

**The book, chapter by chapter**

| File | Chapter | Open it for |
|---|---|---|
| `references/book/why-cycles.md` | Cycles in seconds: what a cycle is, and the trap | what a cycle is, and why a found cycle is not yet a trusted one |
| `references/book/scanner-framework.md` | The Cycle Scanner in short | the window, and where the scanner's numbers come from |
| `references/book/technical-analysis.md` | Better technical analysis with cycles | setting an indicator to a cycle |
| `references/book/cyclic-rsi.md` | When the RSI learned to keep the beat | the cyclic RSI, its bands and its states |
| `references/book/testing.md` | Before you trust a peak | the Bartels score, a projection, calendar effects |
| `references/book/cycle-rank.md` | What the eye sees in a spectrum | the Rank next to the strength |
| `references/book/stability-score.md` | The Cycle Stability Score | whether a cycle still runs, and the dominant cycle |
| `references/book/consensus-score.md` | The Cycle Consensus Score | the vote, the camps, the bands of the score |
| `references/book/consensus-in-practice.md` | The morning before the move | a strong score as a window, a floor or a ceiling |
| `references/book/chips-2026.md` | What the cycles saw in chips | a reading at the bar weighed by the cycles behind it, through one year |
| `references/book/bitcoin-dance.md` | The Bitcoin dance | a rhythm found by understanding one market |
| `references/book/cyclic-channels.md` | Hurst's envelope rebuilt: dynamic cyclic channels | the channels and their stripes |
| `references/book/recommendations.md` | My recommendations | the author's fourteen rules in order of use |
| `references/book/what-next.md` | What you can do next | a first analysis step by step, and the three ways to the engine |

Each file of the book half points to the sections of its chapter for the reasoning, the evidence and the examples.

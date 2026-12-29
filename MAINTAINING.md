# Maintaining the Cycles IQ AI skill

One skill, two halves, three sources. This page says where each part comes from and what is open before the
repository goes public. Set up on 19 Nov 2026.

## The parts and their sources

| Part | Files | Source | How to refresh |
|---|---|---|---|
| The rules and the index | `skills/cycles-iq/SKILL.md` | written here | by hand, when a rule of the book changes |
| The API half | `skills/cycles-iq/references/api.md`, `endpoints.md`, `request-examples.md`, `phase-guide.md`, `consensus-guide.md`, `crsi-signals.md` | the public API skill `whentotrade/cycle-api-skill`, version 1.0.14 (`api.md` is its `SKILL.md` without the frontmatter) | when the API releases: take the changed passages over by hand and keep the differences listed below |
| The book half | `skills/cycles-iq/references/book/*.md` | the book's chapters, distilled in the book folder (`/book-skill` there) | run `/book-skill` in the book folder, then its `sync_cycles_iq.py` |
| The first run | `first-run.md`, `first-look.md` at the root, and their copies in `skills/cycles-iq/` (an installed skill carries only that folder; the root files are the masters, copy them after every change) | written for the chapter "What you can do next", tested on the live MCP connection on 13 to 15 Nov 2026; this repository is their home now | by hand; test every change on the live connection |

## Where the API half differs from the public API skill 1.0.14

The book's rules win where the two differed. Changed on 19 Nov 2026:

- **The dominant cycle** is chosen by the Rank and the Stability Score (ranked 1, unless below 0.4), never by
  strength: the workflows in `api.md`, the reading note in `endpoints.md`, the examples in three languages.
- **No Rank is no Rank:** where the ranking did not run, the text no longer says "rank by strength".
- **The Bartels score** is called a filter up front, not "statistical significance".
- **A projection** is read for the next turn only, as a window in time.
- **The consensus:** the introduction, "How to read the score" and "Rules for use" of `consensus-guide.md` are
  rewritten on the book's reading (a window, a floor or a ceiling; read against price; quiet within 20, leaning up to
  60, strong beyond). Out: "The Predictive Edge", "Use Cases by Analyst Type", "Validation Summary" with their
  test numbers and their words on entries, exits and hedging.
- **The cyclic RSI's value** from -3 to +3 is described by its bands, not as bearish to bullish.
- **The examples** scan 30 to 400 bars on 1,200 bars, with the stability scores and the ranking switched on.
- **The pointer to the cycle-tools skill set** is out.

## Open before the repository goes public

1. **Where the closes come from.** Settled on 25 Dec 2026 (the author: no free market data): the run files, `SKILL.md`
   and the README say that the reader brings the closes (a dataset in the application, another data connection, a
   file), and that markets by id need the feature market data. Open in the product, not here: the upload of a file on
   the Free plan, a shorter form for storing a dataset through MCP (1,200 bars are one call of about 48,000
   characters today), and whether a small set of markets becomes free. Bring the three files to that state when it
   is decided.
2. **The Rank on the free plan.** `api.md` says that the ranking of the dominant peaks needs the PRO features (the
   trial, Pay as you go, Scale). The book's free plan keeps the cycle analysis, and its rule for the dominant cycle
   needs the Rank. Settle it in the product, then here.
3. **The length of the cyclic RSI inside the consensus.** The consensus route gives the cyclic RSI half its source
   cycle as the length, so its RSI runs over a quarter of that cycle. `crsi-signals.md` calls this the consensus's own
   setting. Confirm that it is intended.
4. **The licence.** Today: MIT for the API half, CC BY 4.0 for the rules of the book. One licence for all of it would
   be simpler.
5. **The public API skill.** `whentotrade/cycle-api-skill` keeps working for its users. Decide whether it gets a
   pointer to this skill, or is renamed into it.
6. **The consensus on the free plan.** The book says that the free plan, after the free trial, has no consensus
   score. `api.md` lists no such limit for the Free plan. The product's side recommends to leave the consensus open
   over the API and the connector (28 Dec 2026): the book promises less, nobody complains about more. So the two
   may differ here on purpose; say it in one line when that is decided.
   **The trial (28 Dec 2026):** 14 days, 60 calls a minute, 2,500 calls in all, for accounts from 30 December 2026;
   the book names no number of days any more ("during your free trial"). `api.md` and `endpoints.md` carry the new
   numbers from the product's brief of that day; the plan's label in the answers of `my_limits`, the stored datasets
   and the streams of the trial are not checked against the live product yet. Check them once the change is live,
   together with what the Free plan opens in the application.
   **The Free plan as decided on 28 Dec 2026 (not live on 29 Dec; it goes live with the product's publish):** no
   consensus score on Free on any way; the exact answers are in `api.md` under the table of plans, taken from the
   product's text of 28 Dec 2026, and the two run files say what an assistant does then (one sentence, the cyclic
   RSI of the dominant cycle from its own tool, line 4 of the note). Tested against that text as a stored example
   only. Once it is live: test both run files on a fresh free account, and bring the rest of the API half in line
   with the public API skill of that day (the table's column "PRO features" for Free is older than the product:
   the ranks answer on Free).
7. **Reading a strong score against price.** Settled on 25 Dec 2026: for the reader's own dataset the projected series
   carries the closes (tested); for a market by id the assistant asks the reader one question. A derived fact about
   price in the answers would make the question unnecessary; it is asked of the product.
8. **A last test** on the live MCP connection with a fresh free account: both first-run files, and three questions
   outside them.

## Version

0.9.0: prepared with the book's final reading copy of 19 Nov 2026. 0.9.1 (25 Dec 2026): the book half on the finalized
book (the chapter on the chip index in, the Bitcoin chapter's end), the run files rewritten for a reader who brings
the closes. 1.0.0 is the version published with the book.

## Tested on 19 Nov 2026

A fresh reader with nothing but this skill answered eight questions the book answers (the dominant cycle among three,
a high Bartels score with a low Stability Score, a score of -82 with price already falling, the length for the RSI and
for the cyclic RSI route, three turning dates and a price target, no Rank on the free plan, natural gas and the
calendar, a score of +85 and "is today the low"). All eight came back as the book reads them. The contradictions it
found between the files are mended (the reading of the scan, the stability score's wording, the projection's narrow
band, a word on currency pairs, the tools by name) or stand in the list above, where the product has to decide.

## Tested on 25 Dec 2026

The run files went through on the live connection six times: gold, the S&P 500, Siemens and crude oil by their ids
(an account with market data), and the chip index from a reader's own file of closes, stored as a dataset, with both
files. Both files gave the same dominant cycle, the same window of the next turn and the same reading of the score.
What the runs found is mended in the files (the projection's numbers, the states of the cyclic RSI in plain words,
the check after storing, the note's sixth line) or asked of the product (the list above). Not tested: a fresh free
account.

**Later the same day, on Lars' word** (ask where the closes come from, the reader's own data first, FRED as one easy
example; the closes as plain values; the day the analysis stands on in the first line): six more runs with the
S&P 500 and the chip index. Three on the text before the change (a download by code, a stand-in for a data
connection, the real FRED connection; each stored 1,200 bars, two of them typed by hand in one call of about 48,000
characters). Three on the new text, without a code tool: the S&P 500 through the real FRED connection twice, and
the chip index from a reader's own file with first-run.md. All went through with no failed call and nothing stored.
The dominant cycle and the window of its next turn were the same in every run. The score moved with the number of
closes: +100 on 1,129 closes, +80 on 1,200 and on 1,212. So the files ask for four years and ten months, about
1,200 closes. Known limits without a code tool: the typed list is checked by the engine's count and by the last 60
closes the projection sends back, not value by value; the date of the turn is counted by the assistant. Not tested:
a fresh free account; an assistant of another maker.

# Maintaining the Cycles IQ AI guide

A guide of text files that a reader's assistant opens when asked. It is not an installable skill any more (the
author, 31 Dec 2026: "guide, yes"). This page says what lives where, where each file comes from, and what is open
before the repository goes public.

## Three homes

| What | Where | Loads |
|---|---|---|
| The plugin "Cycles IQ" with the skill `cycle-analysis` | `cyclesiq/cycles-iq-plugin` (Claude's directory; the ChatGPT side in OpenAI's review) | by itself, whenever the user asks about cycles |
| This guide | `cyclesiq/cycles-iq-ai-skill` | only when the user asks for a file |
| The developer API skill | `cyclesiq/cycle-api-skill` | for readers who write code: routes, code examples, field guides |

Why a guide and not a second skill: an assistant picks a skill by its description. Two skills that claim the same
questions can each be picked, and they can differ. A file is read only when the user asks for it.

## The files and their sources

| Part | Files | Source | How to refresh |
|---|---|---|---|
| The first run | `first-run.md`, `first-look.md` | written here for the chapter "What you can do next"; tested on the live MCP connection | by hand; test every change on the live connection. Tell the plugin's side when `first-run.md` changes in substance: the same onboarding is planned for the plugins |
| The rules | `rules.md` | the sixteen rules, written here from the book | by hand, when a rule of the book changes |
| The chapters | `chapters/*.md` | the book's chapters, distilled in the book folder (`/book-skill` there) | run `/book-skill` in the book folder, then its sync tool |

## What left on 31 Dec 2026, and where it is now

- **The install option:** `.claude-plugin/`, the README section "Install it as a skill", `skills/cycles-iq/SKILL.md`
  with the front matter that made it load by itself, and the copies of the two run files inside the skill folder.
  The package name `cycles-iq` is the live plugin's name.
- **Six chapters the plugin carries:** `consensus-score`, `consensus-in-practice`, `cycle-rank`, `stability-score`,
  `cyclic-rsi`, `scanner-framework`. Their rules stand in `rules.md` (rules 2 to 12) in short.
- **The API pages:** `api.md`, `endpoints.md`, `request-examples.md`, `phase-guide.md`, `consensus-guide.md`,
  `crsi-signals.md`. They live in the developer API skill. What only these copies held (the book's reading rules
  worked into the examples, and the Free plan's answer for the consensus) went as a list to the product's side on
  31 Dec 2026. The two run files keep the Free plan's case in their own words.
- **Still here until the plugins carry them:** `chapters/technical-analysis.md` and `chapters/testing.md`. They
  leave after the plugins have them (after OpenAI's approval). Since 31 Dec 2026 the developer API skill carries a
  copy of both (its version 1.0.22, taken from this branch at 1d3b0ac, with the credit line). **When one of the two
  files changes here, tell the product's side in the same round:** a chapter then changes in the guide, in both
  plugins and in the developer skill together.

Everything that left is in this repository's history (the branch `main` before the guide, commit 0bc2a5f). Keep that
commit reachable: merge the guide without rewriting history. The product's side takes the wording of the book's
reading rules from it for the developer API skill, if the author says yes.

## Open before the repository goes public

1. **The order before print.** The book prints: "Read the file first-run.md at github.com/cyclesiq/cycles-iq-ai-skill,
   ask me its questions, and follow it." That works only when the repository is public. So: public (the author's
   word), then one test each in Claude and in ChatGPT with the printed sentence (does the assistant open the file
   from that address), then the print files.
2. **The repository's name** still says "skill". A new name is cheap before print and not after. If the author says
   nothing, the address stays.
3. **The Free plan is live** since 30 December 2026, 19:53 UTC (the product's side, 31 Dec 2026). Still to do: test
   both run files on a free account (the consensus refusal was tested against a stored example only, 29 Dec 2026).
4. **The plugin installed and a run file read:** test that the run follows the file where the plugin's skill says
   something else (the plugin's skill suggests the explorer first; the run files scan with the ranking and the
   consensus along). Both run files say that they win for the run.
5. **The length of the cyclic RSI inside the consensus** (half the source cycle, so its RSI runs over a quarter):
   asked of the product, not settled.

Done on 31 Dec 2026: the author's yes to the README, `rules.md` and the book's new sentences ("yes, set the four
changes in"); the guide merged into `main` without rewriting history; the book's chapter and glossary carry the new
texts; `chapters/what-next.md` brought up to the chapter (the plugin in Claude, the guide).

Added on 31 Dec 2026, late, on the author's question whether the guide should help with the connection: both run
files start with a check. An assistant without the tools of the connection does not start the run; it says how the
connection is added (Claude's directory, or the address for other assistants; the steps at
marketzeitgeist.com/docs/getting-started) and asks for the sentence again. Not tested on an assistant without the
connection.

## Version

0.9.0: prepared with the book's final reading copy of 19 Nov 2026. 0.9.1 (25 Dec 2026): the book half on the finalized
book, the run files rewritten for a reader who brings the closes. 0.10.0 (31 Dec 2026): a guide, not an installable skill; on `main` since that evening, on the
author's yes. 1.0.0 is the version published with the book.

## Tested on 19 Nov 2026

A fresh reader with nothing but the skill of that day (rules, API pages and all fourteen chapters) answered eight questions the book answers (the dominant cycle among three,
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

# Maintaining the Cycles IQ AI guide

A guide of text files that a reader's assistant opens when asked. Nothing is installed from it. This page says what
lives where and where each file comes from.

## Three homes

| What | Where | Loads |
|---|---|---|
| The plugin "Cycles IQ" with the skill `cycle-analysis` | `cyclesiq/cycles-iq-plugin` | by itself, whenever the user asks about cycles |
| This guide | `cyclesiq/cycles-iq-ai-skill` | only when the user asks for a file |
| The developer API skill | `cyclesiq/cycle-api-skill` | for readers who write code: routes, code examples, field guides |

Why a guide and not a second skill: an assistant picks a skill by its description. Two skills that claim the same
questions can each be picked, and they can differ. A file is read only when the user asks for it.

## The files and their sources

| Part | Files | Source | How to refresh |
|---|---|---|---|
| The first run | `first-run.md`, `first-look.md` | written here for the chapter "What you can do next" of the book; tested on the live connection | by hand; test every change on the live connection |
| The rules | `rules.md` | the sixteen rules, written here from the book | by hand, when a rule of the book changes |
| The chapters | `chapters/*.md` | the book's chapters, distilled from the book's text | distilled again when a chapter of the book changes |

The plugin's skill carries six chapters of the book in a short form: the Cycle Scanner, the Cycle Rank, the Cycle
Stability Score, the cyclic RSI, the Cycle Consensus Score and the consensus score in practice. Their rules stand
in `rules.md` in short. The files in `chapters/` are the chapters the plugin does not carry. The developer API skill
carries a copy of `chapters/technical-analysis.md` and `chapters/testing.md`.

The pages on the routes of the cycles API are in the developer API skill, not here.

## The page

The files are also served as a web page, from this repository itself. `index.html` is that page's start: it says
the same as `README.md` and links every file, so that an assistant that opens the page finds each file by a link.
When `README.md` changes, `index.html` changes with it. The empty file `.nojekyll` makes the page serve every
text file as it is, under its own name.

## The start of a run

Both run files start with a check of the connection. An assistant without the tools of the Cycles IQ connection
does not start the run. It says how the connection is added and asks for the sentence again. The steps for each
assistant are at marketzeitgeist.com/docs/getting-started.

## How the run files were tested

On the live connection, with gold, the S&P 500, Siemens, crude oil and the chip index, from a market id, from a
reader's own file of closes and through a free data connection. Both files gave the same dominant cycle, the same
window of the next turn and the same reading of the score in every run. The number of closes moves the score, so the
files ask for about 1,200 closes. Without a code tool the assistant counts the date of a turn itself and says so.

The book sends its reader to the start page, where he copies the start sentence. That sentence ("Read https://guide.cyclesiq.com/first-run.md, ask me its questions, and follow
it.") was tested on 31 Dec 2026 in Claude and in ChatGPT. With the connection, both read the file and asked the
first question. Without it, Claude did not start the run and said how the connection is added.

The address is written in full, with `https://` in front. ChatGPT opened the file only in that form: the same
address without `https://` was refused three times out of three ("URL is not accessible via this tool"). Claude
read both forms. So no page of the guide and no text that names it gives the address in the short form inside a
sentence for an assistant.

The files are kept at github.com/cyclesiq/cycles-iq-ai-skill, and the older sentence with that address keeps
working.

## Version

0.10.1 (31 Dec 2026): public ahead of the book. 1.0.0 is the version published with the book.

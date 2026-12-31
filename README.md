# The Cycles IQ AI guide

Text files for your AI assistant, from Lars von Thienen's book *Decoding the Hidden Market Rhythm, Part 3: From
Detecting Cycles to Trusting Them*. Your assistant reads a file when you ask it to. Nothing is installed.

The book says why. The guide takes your assistant through a first analysis by the book's rules.

> Status: the book is in preparation for print. The guide is open ahead of it. The companion repository opens when the book is published.

## Start here

**1. Connect your assistant to the Cycles IQ engine.**

- In Claude: add the Cycles IQ plugin from Claude's directory. It brings the connection to the engine and a skill for
  cycle analysis.
- In any other assistant that speaks MCP, the standard by which an assistant uses an outside tool: add
  `https://api.cyclesiq.com/mcp` as a connector.

Sign in with your Cycles IQ account. An account is free, at app.cyclesiq.com. Never type a key into a chat.

**2. Tell your assistant:**

> Read https://guide.cyclesiq.com/first-run.md, ask me its questions, and follow it.

It will ask you four short questions and take you through one market: the cycles, the dominant cycle, the window of
its next turn, the vote of the cycles, and a note for your journal.

If you want no questions:

> Read https://guide.cyclesiq.com/first-look.md and follow it for the S&P 500.

Type the address in full, with `https://` in front. Some assistants open an address only when it is written out like this.

Put your own market in the place of the S&P 500.

The engine analyzes the daily closes you bring. Your assistant will ask you for them: a dataset you have loaded in
the Cycles IQ application, a file with a date and a close in every row, or another data connection of your assistant.
Finding a market by its name needs the feature market data, which not every account has.

## The guide and the plugin

The plugin's skill works by itself. Whenever you ask your assistant about cycles, it knows which tool answers which
question and how to read each number.

The guide does nothing by itself. It is read when you ask for one of its files. It adds what the plugin does not
carry: the first run with its questions and its note for your journal, the rules of the book on one page, and the
chapters that are about understanding a market more than about a number.

An assistant that has the connection to the engine but no plugin can work from the guide alone. Tell it to read
`rules.md` first.

## What is inside

```
first-run.md      the first run, with four questions
first-look.md     the short run, without the four questions
rules.md          the rules of the book on one page, with the engine's tools and fields
chapters/         the rules of single chapters, each with the sections of the book for the reasoning
├── why-cycles.md           Cycles in seconds: what a cycle is, and the trap
├── technical-analysis.md   Better technical analysis with cycles
├── testing.md              Before you trust a peak
├── chips-2026.md           What the cycles saw in chips
├── bitcoin-dance.md        The Bitcoin dance
├── cyclic-channels.md      Hurst's envelope rebuilt: dynamic cyclic channels
├── recommendations.md      My recommendations
└── what-next.md            What you can do next
```

## What it does not do

It does not tell you to buy, to sell or to hold. It gives no price, no target, no stop and no position size. A cycle
gives a window in time for a turn. The engine measures, and the reading is yours.

## If you write code

The routes of the cycles API, code examples and the guides to its fields are in the developer API skill:
[github.com/cyclesiq/cycle-api-skill](https://github.com/cyclesiq/cycle-api-skill). The documentation is at
api.cyclesiq.com/apidocs.

## The book and its companion

The reasoning behind every rule is in the book. The settings of every scan, the results of every test and the scripts
behind the figures are in the companion repository:
[github.com/cyclesiq/cycles-book-companion](https://github.com/cyclesiq/cycles-book-companion).

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE.md](LICENSE.md).

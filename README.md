# The Cycles IQ AI skill

A small set of text files for your AI assistant. They teach it two things in one place: how to use the Cycles IQ
engine, and how to read its numbers the way Lars von Thienen's book on market cycles does.

The book says why. This skill applies its rules.

> Status: in preparation. This repository becomes public when the book is published.

## Start here

Connect your assistant to the engine (next section). Then tell it:

> Read the file first-run.md at github.com/whentotrade/cycles-iq-ai-skill, ask me its questions, and follow it.

It will ask you four short questions and take you through one market: the cycles, the dominant cycle, the window of
its next turn, the vote of the cycles, and a note for your journal.

If you want no questions:

> Read the file first-look.md at github.com/whentotrade/cycles-iq-ai-skill and follow it for the S&P 500.

Put your own market in the place of the S&P 500.

The engine analyzes the daily closes you bring. Your assistant will ask you for them: a dataset you have loaded in
the Cycles IQ application, a file with a date and a close in every row, or another data connection of your assistant.
Markets by their id need the feature market data, which an account gets on request.

## Connect your assistant to the engine

The engine is reached through MCP, a standard that lets an AI assistant use an outside tool.

- Add `https://api.cyclesiq.com/mcp` as a connector in Claude, ChatGPT or any other assistant that speaks MCP, and
  sign in with your Cycles IQ account. An account is free, at app.cyclesiq.com.
- In Claude Code, with a key instead of the sign-in:

```
claude mcp add --transport http cycles-iq https://api.cyclesiq.com/mcp --header "X-API-Key: <key>"
```

You create a key in the Cycles IQ application, under Account and API. Never type your key into a chat.

## Install it as a skill

The files are plain Markdown, so any assistant that loads skill files can use them. In Claude Code:

```
/plugin marketplace add whentotrade/cycles-iq-ai-skill
/plugin install cycles-iq@cycles-iq-ai-skill
```

## What is inside

```
first-run.md                     the first run, with four questions
first-look.md                    the short run, one question at most
skills/cycles-iq/
├── SKILL.md                     where to start, the rules, how to call the engine, the index
├── first-run.md, first-look.md  the same two files, for an assistant that has only this folder
└── references/
    ├── api.md                   supplying data, plans and limits, MCP, routes, answers, pitfalls
    ├── endpoints.md             every public route
    ├── request-examples.md      curl, Python, JavaScript, C#
    ├── phase-guide.md           phase strings and phase scores
    ├── consensus-guide.md       the consensus route: request, fields, formula, reading
    ├── crsi-signals.md          how the engine derives the state of the cyclic RSI
    └── book/                    the rules of the book, one file per chapter
```

## What it does not do

It does not tell you to buy, to sell or to hold. It gives no price, no target, no stop and no position size. A cycle
gives a window in time for a turn. The engine measures, and the reading is yours.

## The book and its companion

The reasoning behind every rule is in the book. The settings of every scan, the results of every test and the scripts
behind the figures are in the companion repository:
[github.com/whentotrade/cycles-book-companion](https://github.com/whentotrade/cycles-book-companion).

## Licence

- The API half (`references/api.md`, `endpoints.md`, `request-examples.md`, `phase-guide.md`, `consensus-guide.md`,
  `crsi-signals.md`) and every code example: MIT, see [LICENSE](LICENSE).
- The rules of the book (`SKILL.md`, `references/book/`, `first-run.md`, `first-look.md`): Creative Commons
  Attribution 4.0 International (CC BY 4.0), see [LICENSE-CONTENT.md](LICENSE-CONTENT.md).

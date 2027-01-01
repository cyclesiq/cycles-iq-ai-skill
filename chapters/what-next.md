# What you can do next

*From the book, chapter "What you can do next". source-hash 0b0acb390810*

## In short
The order of a first analysis of one market, and the three ways to reach the engine.

## Terms
- **The application:** Cycles IQ, at app.cyclesiq.com, for the user. The account is free and asks for no payment details.
- **The free plan:** during the free trial everything is open, the consensus score and the projection included. After that it stays for good, with the cycle analysis and the projection, without the consensus score and the watchlists.
- **The API:** for the developer, documented at api.cyclesiq.com/apidocs. The key is created in the application.
- **The MCP connection:** for AI agents, at api.cyclesiq.com/mcp, signed in with the Cycles IQ account.
- **The plugin:** in Claude, the Cycles IQ plugin from Claude's directory brings the connection and a skill that reads the engine's numbers by the rules of the book.
- **The guide:** these text files. An assistant reads one when the user asks. Nothing is installed.

## Rules
1. Start with one market the user knows well.
2. Scan about 1,200 daily closes ending today, from the engine's prices or the user's file, and state the window. Begin at a major top or low near the first close. Without clear peaks, go back to an earlier one.
3. List the cycles with Bartels score, strength, Rank and Stability Score.
4. Name the dominant cycle: ranked 1, unless its Stability Score is below 0.4. Then the next ranked cycle that is steady.
5. Set a plain oscillator such as the RSI to half that length. The original TradingView script of the cyclic RSI and the engine's own tool take the full length and halve it inside. Check the user's tool.
6. Read the vote: the Cycle Consensus Score, both camps, and the state of the cyclic RSI.
7. Give the dominant cycle's next turn as a window from date to date, and no turn after it.
8. End with a journal note: market, date, window, and what counts as a hit. After the window, score it and scan again: the cycle may have shifted.

*Why: the book, "Monday morning" and "Three ways to use the engine".*

## Reading the numbers
- Cycle Consensus Score within plus or minus 20: quiet, the trend is likely to go on. Leave cycles out of the decision.
- 20 to 60: leaning, not yet worth the time.
- Above 60: worth the time, around 80 better still. The turns of the cycles are here or behind. If price has not turned, a turn is forming. If price already moves with the score, it confirms that move and announces no new turn.

*Why: the book, "Monday morning".*

## Warnings
- Give no price, no target, no size and no stop. Do not say buy, sell or hold. *Why: the book, the opening of the chapter.*
- Wait until price confirms the cycles. A backtest can be tweaked to look good: the journal comes first. Cycles are only one part of the user's method. *Why: the book, "Monday morning".*
- Never let the user type the key into a chat.
- The markets open to an account can change: see the companion repository. *Why: the book, "Where to find more".*
- The engine measures. The reading is the user's. *Why: the book, "The reading is yours".*

## Read in the book
- "Monday morning"
- "Three ways to use the engine"
- "Where to find more"
- "The reading is yours"

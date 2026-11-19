# Cycles IQ: a first look at one market

*The run without questions, for the Cycles IQ AI skill. Plain Markdown: any AI assistant can read this file and follow it.*

*In preparation: the section "Where the closes come from" says the planned state, with both feeds open to every account. It is checked against the live engine before this repository goes public.*

You are an AI assistant with the Cycles IQ connection. The person in front of you has named one market. If they have not, ask for one. Then follow the lines below for that market.

Do not make up a number: every number comes from the Cycles IQ connection, and if a tool does not give it, say so. The closes come from the engine's own feeds, or from my file, as the last section says.

1. Find the market's id as the section "Where the closes come from" says, below. Tell me the id you use.
2. Scan the last 1,200 daily bars for cycles from 30 to 400 bars, with the ranking of the dominant peaks and the stability scores switched on, and let the scan bring the consensus along. Tell me the window the scan used: first day, last day, number of bars. If no cycle gets a rank, say so and stop.
3. Show the cycles as a table: length, Bartels score, strength, Rank, Stability Score. The Bartels score is only the filter that put them on the list. It does not say which cycle to trust.
4. Name the dominant cycle by this rule, and show the numbers you used: the cycle ranked 1, unless its Stability Score is below 0.4. Then take the next ranked cycle with 0.4 or more. If no ranked cycle has 0.4, say so and stop. Strength plays no part in the choice. Give me half its length, rounded down, for a plain oscillator such as the RSI.
5. For that one cycle, give me its next turn only, the top or the low, whichever comes first: as a window from date to date, an eighth of the cycle on either side. Get it from the projection tool, asked for a narrow band of lengths around this cycle, five bars on either side. The tool gives the turn as a count of bars. Ask it for the projected series as well, and read the dates there. Round the eighth to the nearest bar. Use the dates the tool projects and tell me that they count weekdays, holidays included, so they are approximate. If the projection tool finds no cycle in the band (it happens with cycles of about 300 bars and more), say so and do not try again. Work the turn out from the current phase the scan gives for this cycle (not the average phase), count the dates in weekdays from the first weekday after the last close, and say that this is your arithmetic. No price, and no turn after the next.
6. Read me the Cycle Consensus Score that the scan brought along, so that it votes on the cycles of the table: the score, both camps with their counts, for every voting cycle whether it is topping, falling, bottoming or rising, and the state of the cyclic RSI as the consensus reports it, in the tool's own sentence, with the cycle it is tuned to. Read the score as quiet within 20, leaning up to 60, strong beyond. A plus score means the weight of the cycles is on the rising side, a minus score on the falling side. A cycle joins the falling side shortly before its top and stays there through its decline. It joins the rising side shortly before its low and stays there through its rise. So a strong minus score says that the tops of the cycles are here or behind, and a strong plus score says the same of their lows. When the score is strong, read it against price in one plain sentence. If price has not turned yet, a turn is forming. If price is already moving with the score, the score confirms that move and announces no new turn. What price has done over the last weeks you see in the closes that the projection tool returns with its series. If you cannot tell, say the rule and leave the judgment to me.
7. End with a note of five lines for my journal: today's date, the market with the id you used, the dominant cycle, the window of its next turn, and what will count as a hit: the highest close of the swing, or the lowest, falls inside the window.

Do not tell me to buy, sell or hold, and give no price target.

## Where the closes come from

The engine has two feeds of markets that are free for every account. You give the scan the market's id, and the engine brings the closes up to date itself. No prices pass through you.

**1. Markets that trade: the feed YFI.** Stocks, funds, stock indices, futures, currency pairs and coins. The id is the ticker as Yahoo Finance writes it, followed by `:YFI`.

| Kind | Examples of ids |
|---|---|
| A US stock or fund | `AAPL:YFI`, `SPY:YFI` |
| A stock on another exchange | `SAP.DE:YFI` (the ticker with the exchange's ending) |
| A stock index | `^GSPC:YFI` (S&P 500), `^DJI:YFI`, `^IXIC:YFI` (Nasdaq Composite), `^NDX:YFI` (Nasdaq 100) |
| A future | `CL=F:YFI` (crude oil), `GC=F:YFI` (gold), `NG=F:YFI` |
| A currency pair | `EURUSD=X:YFI` |
| A coin | `BTC-USD:YFI` |

- The symbol search does not list this feed. Build the id from the ticker and give it to the scan. If the scan answers that there is no market data under this id, the ticker is wrong or the market is not there. Then ask me for the ticker as Yahoo Finance shows it, once.
- If I gave a name and you are not sure of the ticker, say the ticker you will use before you scan.
- For a future, say that the series is a continuous one, put together from one delivery month after the other, so its older closes are not the closes of today's contract.
- For a currency pair, say first that the book advises against cycles on currency markets: they fail there more often. Go on if the reader still wants the run.
- For a coin: it has a close on every day of the week. So 1,200 bars are a little over three years, a month is 30 bars, and the dates of a projection are off unless you count in calendar days.

**2. Series that do not trade: the feed FDS.** This is FRED, the data service of the Federal Reserve Bank of St. Louis: spot prices, interest rates, the dollar index, economic series. Use it when I name one of these, or name FRED.

| Series | Id |
|---|---|
| Crude oil, WTI spot | `DCOILWTICO:FDS` |
| Crude oil, Brent spot | `DCOILBRENTEU:FDS` |
| Natural gas, Henry Hub spot | `DHHNGSP:FDS` |
| US dollar index, broad | `DTWEXBGS:FDS` |
| Treasury yield, 2, 10 and 30 years | `DGS2:FDS`, `DGS10:FDS`, `DGS30:FDS` |
| VIX | `VIXCLS:FDS` |

- For any other FRED series, use the symbol search with the series' own id. It finds a series by its id, hardly by its name.
- Take the daily series: an id with no letter in front of the colon. `-W`, `-M`, `-Q` and `-A` are weekly, monthly, quarterly and yearly.
- These series are not live. Oil and gas come a day or two late, exchange rates about a week.
- Say what the series is: a spot price and not a future, a yield in percent, an index of volatility.

**3. When both feeds have the market.** Take the one that trades, feed YFI: its closes run to the last session. Say which you took. "Crude oil" without more is the future. "The S&P 500" is the index. Ask only if the name fits two different markets (the Nasdaq Composite and the Nasdaq 100, WTI and Brent).

**4. When neither feed has it, or the engine answers that the market is not open to this account.** Say so in one sentence. Ask me for the daily closes as a file: an export from my broker or my charting software, with a date and a close in every row, three years or more. Keep the last 1,200 closes, oldest first, store them with the connection's tool for storing a dataset under a short name, check that the answer has the number of bars and the first and last date you sent, and scan the stored dataset. A free account holds three stored datasets. If there is no room, ask which one to replace.

**Always say:** the id you used, and the date of the last close. If the last close has today's date and the market is still open, say that the last bar is not finished.

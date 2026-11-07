# Written definition: 50/200 moving-average long/short backtest on SPY

This is the written definition I gave a brand-new Claude Code session, together with a daily SPY price file, so that it could rebuild the backtest independently. It deliberately contains no results: no trade counts, no final values, no drawdowns. It comes from my Medium article "I Backtested the Golden Cross Without Writing a Line of Python".

1. Signal: At each close, compute the 50-day and 200-day simple moving averages of adjusted close, including that day's price. Signal is +1 (long) if the 50 is strictly above the 200, and -1 (short) otherwise.
2. First 199 days: The first 199 days (1993-01-29 to 1993-11-10) have no 200-day average, so there is no signal and they are not in the backtest. The 200th row, 1993-11-11, is the first day with a signal. Both equity curves start with $10,000 at that day's close.
3. Equal averages: If the two averages were exactly equal, the code would call it short, because the rule is "long only if strictly above".
4. Position: A signal at the close of day t is traded at the close of day t+1. The new position earns returns from that close onward. The signal from day 1993-11-11 is therefore traded at the 1993-11-12 close, so the strategy sits in cash for that one day.
5. Daily return: On each day, return = held position (+1, -1 or 0 for cash) times that day's adjusted-close percent change. Equity compounds from these daily returns. Buy-and-hold uses the same days with a position of +1.
6. Short return: A short earns minus the day's return. Over a whole short trade it compounds daily as the product of (1 - daily return), minus 1, so it can differ slightly from -(exit price / entry price - 1).
7. Trades: A trade is a stretch of time in one position, running from the close where it is entered to the close where it flips. A flip closes one trade and opens the next at the same close. The last trade is still open at the end and is marked to the last close. Trade returns use the daily compounding in item 6.
8. Maximum drawdown: The lowest point of equity relative to its running high, taken on daily closing values. The running high starts at the initial $10,000. Percent drawdown is equity / running high - 1. Dollar drawdown is equity - running high, and its worst point can come from a different episode than the worst percent one.

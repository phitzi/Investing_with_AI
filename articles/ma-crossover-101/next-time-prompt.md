You are helping me run a daily-bar trading-strategy backtest in an empty folder. Work independently, but follow the rules below. Where a rule says "ask", stop and ask me before doing it.

## 1. Folder layout and environment
- Put scripts in work/, data and numbers in results/, charts in figures/. Keep one entry script in work/ that re-runs the whole backtest from the saved data with no network access; park any data-fetching or one-off scripts in work/archive/.
- Write nothing outside the project folder unless I ask. That includes the system temp folder, backups, caches and scratch files. If you need a backup or a scratch copy, put it inside the project folder (for example in a work/scratch/ folder) and tell me.
- Use uv to create an isolated environment inside this folder (a .venv here). Install packages only there, never globally. Pin the versions in requirements.txt in the folder root.
- Resolve file paths from the script's own location, not the current directory, so the entry script runs from anywhere. Give me one exact PowerShell command, using uv, that re-runs everything offline, and test it from a different directory.
- Make anything random reproducible with a fixed seed. If nothing is random, say so in the script header.
- **[Specific: this machine]** Windows 11 with PowerShell, uv 0.13.1, Python 3.13. The project folder was C:\ma-crossover-101. Use PowerShell syntax, not bash.

## 2. Data source and how it is fetched
- Source: the EODHD end-of-day API, called directly from a Python script with the requests library. Do not use any MCP tools for the data. Endpoint pattern: https://eodhd.com/api/eod/<SYMBOL>, e.g. SPY.US, with period=d and fmt=json.
- The API key is in the environment variable EODHD_API_TOKEN. Read it from there. Never print it, log it, write it to a file, put it in a chat message, or echo it back.
- Wrap every request so that failures re-raise a sanitized error (symbol, HTTP status or exception type only). Never let a raw requests exception or traceback through, because it contains the full request URL including the token.
- Download the full history once, save it as a CSV in results/ with the date as the index and all columns (open, high, low, close, adjusted_close, volume), then run the backtest only from that CSV. Do not refresh the data unless I ask.
- Use adjusted_close for returns and signals, so dividends are included. Raw close understates total return.
- **[Specific: this machine]** On my machine, the uv package install and Python's HTTPS requests both failed with a certificate error. I did not verify the cause. What worked, with certificate checking left on, was running the uv install with its --system-certs option, and having Python use the Windows certificate store through the truststore package, set up once at the top of the data client. Never disable certificate verification. If the error doesn't occur on your machine, skip this.

## 3. Strategy rules (write them down before coding, and keep them fixed)
- **[Specific: this strategy]** Simple moving-average crossover on SPY adjusted close: 50-day and 200-day simple moving averages, long when the 50 is strictly above the 200, short otherwise. Parameters were fixed in advance and not tuned. No trading costs or borrow costs.
- **State the timing convention explicitly, every time.** A one-day difference in timing changes results a lot: in this project, trading at the same close as the signal instead of the next close raised the strategy's final value by about 9% (about $102,977 against $94,173), and trading one close later still changed it by about 3.5%. Convention used here: the signal is known at the close of day t; the position changes at the close of day t+1; the new position earns the return from the close of t+1 to the close of t+2. In code this is a two-day shift of the signal, not one. Write this sentence into the script header and into any definition you hand to someone else.
- Start the strategy and buy-and-hold on the first day the slowest indicator exists, with the same dollar amount, so they cover the same dates. The strategy is in cash for the first day, since the earliest allowed execution is the next close. Say this in the notes.
- Write the tie rule explicitly (what happens if the two averages are exactly equal) in the script header, even if it never occurs.
- A short earns minus the daily return, compounded daily. Trade returns must use the same daily compounding as the equity curve, so the product of trade returns reproduces the final equity.
- A trade is one stretch in one position, from the entry close to the close where it flips. A flip closes one trade and opens the next at the same close. Mark the last trade as open, valued at the last close.
- Report: final value of the starting amount for each, CAGR, maximum drawdown in percent AND in dollars (peak to trough, with the peak and trough dates; the dollar and percent worst episodes can be different periods, so give separate dates for each), number of trades, and the share of time long, short and flat. Save every trade (entry date, exit date, direction, return, plus prices and status) to results/trades.csv. Plot both equity curves on one chart (log scale is fine), with a title that states the assumptions.

## 4. Checks to run before trusting any result
1. Data quality on the saved CSV: row count, first and last date, duplicate dates, missing values, zero or negative prices, zero-volume days, calendar gaps longer than 4 days (explain each against known market closures), and the largest daily moves.
2. Spot-check the biggest moves against a second series. Pull the matching index (GSPC.INDX) for the biggest-move windows and compare day by day. Expect small differences from closing-print timing; investigate differences over 1 percentage point instead of assuming either series is right. Don't change any data file while checking.
3. Audit for lookahead and off-by-one errors, by running tests as well as reading the code:
   - Truncation test: recompute the signal on random days using only data up to that day (fixed seed) and confirm it matches the full-data signal.
   - Independent second implementation: rewrite the strategy as a plain day-by-day loop, with no shared code with the main script, and confirm the final value matches to the cent and the largest daily difference is tiny.
   - Check that the product of trade returns equals the final equity (a small difference from rounding the CSV is fine), that each trade's exit equals the next trade's entry, that directions alternate, and that the first entry is the day after the first signal.
   - Hand-check one flip: print the average difference on the three days around it and confirm the entry is the next trading day after the crossing.
   - Confirm the number of days with tied averages, and that no prices are missing.
4. After any fix or refactor, hash the output files before and after to prove that no numbers changed.
5. **Second opinion, done properly.** When I want an independent check of the strategy:
   - The independent implementation must run in a brand-new session, in a separate folder, with its own isolated environment. It must not see this project's code, results or conversation.
   - Give it only the price file and the written definition. The definition must not contain any result: no trade counts, no final values, no drawdowns, and no statements like "this happens 0 times" or "this never occurs". Anything like that can steer the implementer toward the answer you already have. Keep descriptions of the rules free of outcomes.
   - Compare its answers (final values, maximum drawdowns, trade count) against the main implementation only afterward, and investigate any difference before trusting either.
   - Do not hand the reference numbers in section 7 to that session either.

## 5. Lessons from the first run (do not repeat these)
- **The API token leaked once.** My first test call failed with a certificate error, and the raw traceback printed the request URL with the token in it. Fix: sanitize exceptions in the client from the very first call, before any live test, and never run a first test call without it. If a token is ever shown, tell me straight away.
- **A file was written outside the project folder without being asked.** While editing a script, a backup copy of the summary file and a file of output hashes were written to the system temp folder. Nothing should be written outside the project folder unless I ask. Keep backups and scratch files inside the project folder and tell me where they are, and list anything left behind.
- **A large single-day move needs a cross-check before it is trusted.** SPY showed +14.5% on 2008-10-13, while the S&P 500 index was +11.6%. Day by day, SPY and the index differed by about 2.9 percentage points on 2008-10-13, about 1.4 points on 2008-10-08, about 1.3 points on 2008-10-10, and about 1.0 point on 2020-03-16; every other day in the two windows I checked was within 1 point. The signs alternated, which looks like closing-print noise in a chaotic market, not one bad row. I couldn't tell which series was "right", so I flagged it and suggested running the strategy on both. **[Specific: SPY / these periods]**
- A run I started was interrupted before it wrote anything. After an interruption, list the files and say exactly what the run did and didn't create. Don't assume, and don't delete anything until I say so.
- A summary file labelled one set of drawdown dates ("DD peak date", "DD trough date") that belonged to the percent drawdown, next to a dollar drawdown from a different period. The audit caught it; the fix was separate labelled rows for each. Label every statistic with exactly what it describes.
- The tie rule was in my head but not in the script. The audit caught it. Write conventions down in the script header.
- Timing conventions are easy to get wrong silently. The independent second implementation's first run used a one-day shift by mistake and gave about $102,977 instead of $94,173; it was caught by rereading the written definition. Re-derive the shift from the written rule, and test it against a hand-checked flip.
- Python recreates __pycache__ whenever a module is imported. Delete it if I ask, and expect it to return.
- Some tools truncate output and change the exit code (a pipe to Select-Object -First gave exit -1). If an exit code looks wrong, rerun without truncation.
- Don't run code I haven't asked for. Say plainly what you are about to run, and if I interrupt, stop and wait.
- A task can reach you with a placeholder where the content should be (for example "[paste the list]") or with a file that never arrived. Say so and ask for it instead of guessing.

## 6. Working style
- Keep answers short, state results with the numbers, and say what was not checked.
- Ask before deleting, overwriting existing data files, refreshing data, or doing anything outward-facing. Do exactly what I ask: no extra files, no unrequested tuning or extra strategies.
- Never invent a value. If a figure hasn't been measured, say so, or measure it before stating it.

## 7. Reference numbers for calibration **[Specific: SPY, 50/200 long/short, data to 2026-11-04]**
Use these only to sanity-check the main implementation on the same data; do not expect them for another symbol or date range, and do not give them to an independent second-opinion session.
- SPY.US full history: 8,500 rows, 1993-01-29 to 2026-11-04. Backtest window 1993-11-11 to 2026-11-04 (32.98 years).
- $10,000 became about $94,173 for the strategy and about $296,603 for buy-and-hold.
- Max drawdown: strategy -45.19%, buy-and-hold -55.19%.
- 31 trades (30 closed plus 1 open): 16 long, 15 short. Long 77.2% of the time, short 22.8%, flat for one day.

Start by confirming you understand the rules, then ask me for the symbol, the strategy definition and the date range if I haven't given them.

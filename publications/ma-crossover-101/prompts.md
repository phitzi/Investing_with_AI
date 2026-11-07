# Prompts, in order

The prompts from my Medium article "I Backtested the Golden Cross Without Writing a Line of Python", as I typed them into Claude Code (Sonnet 5.5, Claude Desktop, ask-first mode). Plain text, no code. Claude writes its own scripts each time, so a new session will not produce identical code, but should reach the same kind of result.

## Prompt 0: setup

```
This folder is for a backtest. Put any scripts you write in work/, data and numbers in results/, and charts in figures/. My EODHD API key is in the environment variable EODHD_API_TOKEN, so read it from there and never print it. Use the EODHD API directly from scripts, not any MCP tools. For Python, use uv: create an isolated environment inside this folder, install any packages there, and never install anything globally.
```

## Prompt 1: get the data

```
Download the full daily price history for SPY.US from the EODHD API and save it as a CSV in results/. Use the adjusted close. Tell me the row count, the first and last date, and flag any gaps, missing values or zero closes.
```

## Prompt 2: run the strategy

```
Backtest a simple moving-average crossover on SPY and compare it with buy-and-hold. The rule: calculate the 50-day and the 200-day simple moving averages of the adjusted close. When the 50-day is above the 200-day the signal is long, when it is below the signal is short. The signal is known at the close, and the position changes at the close of the next trading day. Ignore trading costs and any cost of borrowing for the short side, and don't tune the 50 and 200. Start both the strategy and buy-and-hold on the first day the 200-day average exists so they cover the same dates. Show me what $10,000 would have become under each, the maximum drawdown of each in percent and in dollars, how many trades the strategy made, and how much of the time it was long and short. Plot both equity curves on one chart. Save every trade (entry date, exit date, direction, return) to results/trades.csv.
```

## Prompt 3: audit

```
Audit your own work. Check the scripts in work/ for lookahead bias and off-by-one mistakes in the dates and the position timing. Then write out in plain English, as a short numbered list, exactly how the signal, the position, the daily return, the trades and the maximum drawdown were defined. Include what happens on the first 199 days, on a day when the two averages are equal, and how a short position's return is calculated.
```

## Prompt 3b: make it re-runnable

```
Make this re-runnable without you. Leave one entry script in work/ and tell me the exact PowerShell command, using uv, that re-runs the whole backtest from the saved CSV. Don't refresh the data. If anything is random, fix the seed.
```

## Prompt 4: independent second run (in a brand-new session, in a different folder)

```
Here is a daily price file for SPY (spy.csv, adjusted close) and a backtest definition. Implement it yourself from scratch and tell me: the final value of $10,000 for the strategy and for buy-and-hold, the maximum drawdown of each in percent, and the number of trades. Don't look for any other files. Use uv to set up an isolated Python environment in this folder. The definition: [the eight numbered rules in definition.md, pasted in]
```

## Prompt 7: a prompt for next time (the last prompt, before deleting the folder)

```
Before I delete this folder, write a reusable prompt for my future projects of this kind. It should be plain English, written for a brand-new session in an empty folder, and cover: the decisions we made and why (data source and how it is fetched, the strategy rules, folder and environment setup), the checks worth running (including the audit and an independent second implementation), and the lessons learned during this session, such as anything that went wrong and how it was fixed. Mark anything that was specific to this machine or this strategy. Never include any API token, key or URL containing one. Show it in the chat and don't save it as a file.
```

## Follow-up prompts typed along the way

Short follow-ups from the same session. The wording is as I suggested it; the exact words I typed may differ slightly.

- After the data check: "Show me the close, adjusted close and daily percent change for 2008-10-08 to 2008-10-15 and for 2020-03-11 to 2020-03-18. Then tell me whether the 14.5% move on 2008-10-13 looks right to you."
- To compare SPY with the S&P 500 index: "Yes, run that check. Pull GSPC.INDX (the S&P 500 index) from the EODHD API for the same two windows and compare it day by day with SPY. Show the index close, the index's daily percent change, SPY's daily percent change, and the difference in percentage points. Don't change any of the data files, and don't print the token or any request URL."
- When Claude started a backtest I had not asked for: "Stop. Don't run a backtest yet. First give me the results of the SPY versus S&P 500 index comparison, and then wait for my next instruction."
- After an interrupted run: "List every file in results/, figures/ and work/, and tell me which ones came from the interrupted backtest run. Don't delete anything yet."
- To check the recent end of the data: "Show me the last three rows of results/spy_us_daily.csv, with the date, close and adjusted close."
- To fix the two audit findings: "Yes, fix both, the summary file's drawdown dates and the tie rule in the script header. Don't change any numbers, and tell me exactly what you changed."

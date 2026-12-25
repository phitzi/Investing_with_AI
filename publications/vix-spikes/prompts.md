# Prompts, in order

The prompts from my Medium article "What Does SPY Do After a VIX Spike?", as I typed them into Claude Code (Sonnet 5.5, Claude Desktop, ask-first mode). Plain text, no code. Claude writes its own scripts each time, so a new session will not produce identical code, but should reach the same kind of result.

## Prompt 0: setup

```
This folder is for an analysis. Put any scripts you write in work/, data and numbers in results/, and charts in figures/. My EODHD API key is in the environment variable EODHD_API_TOKEN, so read it from there and never print it, and make sure no error message or log can ever include the key or a web address that contains it. Use the EODHD API directly from scripts, not any MCP tools. For Python, use uv: create an isolated environment inside this folder, install any packages there, and never install anything globally.
```

## Prompt 1: get the data

```
Download the full daily price history for VIX.INDX and SPY.US from the EODHD API and save each as a CSV in results/. Use the close for the VIX and the adjusted close for SPY. Tell me the row count, first and last date for each, and flag any gaps, missing values or zero closes.
```

## Prompt 2: find the spikes

```
Dates after SPY starts where only the VIX has a value are holidays, so drop them. Find the VIX spikes using three definitions and keep them fixed, don't tune them: (1) VIX close above 30, (2) a one-day rise of 20% or more, (3) a close in the top 5% of all VIX closes seen up to that day, counting the VIX history from 1990 (only use history available at the time, with at least two years of data first). Only count spikes from the date SPY starts. Spikes come in clusters, so group any spike within 20 trading days of the previous one into the same cluster and keep the first day of each cluster. For each definition tell me how many spike days there are, how many clusters, and which years they fall in. Plot the VIX with the cluster start days marked. Save every cluster (definition, first day, VIX close) to results/clusters.csv.
```

## Prompt 3: what SPY did next

```
For each definition, measure what SPY did after each cluster start. Enter at the close of the day after the spike, and measure the return over the next 5, 20 and 60 trading days. Compare with the same measure on every ordinary day in the same period. Show me the number of clusters, the average and median return, and the share of positive outcomes, side by side for the three definitions and the baseline. Make a chart and a table. Save every cluster's returns to results/cluster_returns.csv.
```

## Prompt 4: try to break it

```
Now try to break it. Compare each definition with its own baseline, meaning every day from that definition's first cluster to the end of the data, and show those baseline figures in the table, not the all-days column. Redo the 20 and 60 day results two ways: first leaving out the 2008-09 and 2020 episodes from both the clusters and the baseline days, then listing every cluster's 20-day return one by one so I can see whether a few events carry the average. Tell me honestly whether the effect survives.
```

## Prompt 5: audit

```
Audit your own work. Check the scripts in work/ for lookahead bias and off-by-one mistakes in the dates and horizons. Then write out in plain English, as a short numbered list, exactly how each spike, cluster and forward return was defined. Include what happens in the first two years, where the percentile cannot be calculated yet, what happens when the VIX closes exactly at 30 or rises by exactly 20%, how a cluster's first day and the entry day are chosen, and what happens to a spike too close to the end of the data to have a full 60-day return.
```

## Prompt 5b: make it re-runnable

```
Make this re-runnable without you. Leave one entry script in work/ and tell me the exact PowerShell command, using uv, that re-runs the whole analysis from the saved CSV files. Don't refresh the data. If anything is random, fix the seed.
```

## Prompt 5c: independent rebuild (a new session, with only the two price files)

```
Here are two daily price files, vix.csv (VIX close) and spy.csv (SPY adjusted close), and a definition of three VIX spike rules and the forward SPY returns after them. Implement it yourself from scratch and tell me: for each of the three definitions, the number of clusters, and the median 20-day forward return. Don't look for any other files or folders. Use uv to set up an isolated Python environment in this folder. The definition:

1. Trading days. The trading days are the dates in spy.csv. From the first SPY date onwards, remove VIX rows on other dates (holidays). VIX rows before the first SPY date are kept only as history for definition 3. Spikes are counted only from the first SPY date. A one-day change is measured from the previous remaining day.
2. Spike, definition 1. The VIX close is strictly above 30. Exactly 30.00 does not count.
3. Spike, definition 2. The VIX close is at least 20% above the previous close. Exactly 20% counts.
4. Spike, definition 3. No more than 5% of all VIX closes from the first VIX date through that day, including that day, are at or above that day's close. Exactly 5% counts. At least two years of history are needed first.
5. Clusters. Built separately for each definition. A spike 20 or fewer trading days after the previous spike joins its cluster; 21 or more starts a new one. The gap is measured from the previous spike, not from the cluster's first day.
6. First day. The earliest spike in the cluster.
7. Entry and returns. Enter at the SPY adjusted close one trading day after the first day (day t+1). The h-day return is the close at day t+1+h divided by the close at day t+1, minus 1, for h = 5, 20 and 60.
8. Too close to the end. If the exit day is after the last date in the data, the return is left out of that horizon.
```

## Prompt 6: placebo test

```
Run a placebo test. Take the same number of cluster start days as the VIX-above-30 definition, but pick them at random dates, at least 20 trading days apart, and repeat that 1,000 times. For each random draw measure the same 5, 20 and 60 day SPY returns. Then tell me how often random dates look as good as the real spikes.
```

## Prompt 7: results table

```
Render the final results table as a PNG in figures/ in my standard table style: navy header (#1F3A5F) with white bold text, white body, thin grey grid (#D0D7DE), centered text, the headline row shaded #FFF1E6, 2200 pixels wide.
```

## Prompt 7b: main table

```
Keep that table. Make a second one in the same style, saved as a separate PNG, with the three definitions side by side, each against its own baseline, for 5, 20 and 60 days: number measured, average return, median return and share positive. Shade the 5-day average return row.
```

## Prompt 8: a prompt for next time

```
Before I delete this folder, write a reusable prompt for my future projects of this kind. It should be plain English, written for a brand-new session in an empty folder, and cover: the decisions we made and why (data source and how it is fetched, the spike and return definitions, folder and environment setup), the checks worth running (including the audit and an independent second implementation), and the lessons learned during this session, such as anything that went wrong and how it was fixed. Mark anything that was specific to this machine or this analysis. Never include any API token, key or URL containing one. Show it in the chat and don't save it as a file.
```

# Prompt for next time

Claude's answer to prompt 8, 2026-12-09. Machine- and study-specific lines are tagged inside.

```text
PURPOSE
Test whether a market signal is followed by unusual returns. The worked example
is VIX spikes and what SPY did next. Work one stage at a time and stop after
each so I can steer.

Tags used below:
[MACHINE]  true of the PC this was first built on; check before relying on it.
[ANALYSIS] specific to the VIX/SPY study; replace for a new question.
Everything untagged is a general rule.

FOLDER AND ENVIRONMENT
- Scripts in work/, data and numbers in results/, charts and tables in figures/.
- Python through uv only. Isolated environment inside the folder; never install
  anything globally. Tell uv not to download Python.
- Pin direct package versions in pyproject.toml and keep uv.lock.
  [ANALYSIS] Used Python 3.13, pandas 3.1.2, numpy 2.5.5, matplotlib 3.11.2,
  pandas-market-calendars 5.7.1.
- [MACHINE] Windows with PowerShell. Norton scans encrypted traffic, so uv fails
  with "invalid peer certificate: UnknownIssuer". Fix: add --system-certs. Do
  not turn certificate checking off. Norton can read request addresses,
  including the key, so tell me about this.

DATA SOURCE AND FETCHING
- EODHD API, called directly from scripts, not through MCP tools.
- The key is in the environment variable EODHD_API_TOKEN. Never print it. No
  error or log may ever contain the key or a web address that includes it.
- Why this needs care: EODHD takes the key in the web address, so ordinary
  network errors can leak it. Send every request through one helper that
  catches all exceptions and raises a new one with only the endpoint name and
  status code or error type, without chaining the original. Never print
  response bodies. Test it with fake and malformed keys before using the real one.
- Download full daily history (no date limits) once, save CSVs, and work only
  from those. A later download will differ, because adjusted prices are
  recalculated after each dividend.
- [ANALYSIS] Symbols VIX.INDX (use close) and SPY.US (use adjusted close).

DATA CHECKS
- Row count, first and last date, order, duplicates, missing, zero and negative
  values, high/low consistency, big one-day moves, unchanged values.
- Compare dates with the exchange's own trading calendar, in both directions.
- Check whether today's row is a finished day.
- [ANALYSIS] The VIX had 35 rows on days the New York exchange was closed and
  was missing 1991-03-01. After SPY starts, VIX-only dates are dropped before
  any calculation, which changes how the next day's rise is measured.

DEFINITIONS [ANALYSIS]
Fix them before looking at results and do not tune them.
- Spike (1): VIX close strictly above 30. Exactly 30 does not count.
- Spike (2): close at least 20% above the previous close. Exactly 20% counts.
  Compare in whole cents or round first, to avoid floating-point misses.
- Spike (3): no more than 5% of all VIX closes from 1990 through that day,
  including that day, are at or above its close. No result in the first two
  years of history.
- Count spikes only from the date SPY starts.
- Cluster: a spike within 20 trading days of the PREVIOUS spike (20 joins, 21
  starts a new one). Keep the first day. Chaining can make clusters last months.
- Entry: adjusted close one trading day after the first day (t+1).
- Forward return: close(t+1+h) / close(t+1) - 1, for h = 5, 20 and 60.
- Why t+1: it leaves no doubt the signal was known before buying.
- Too near the end: keep the cluster listed, leave that return blank, and drop
  it from that horizon's average only.

COMPARISONS
- Report number measured, average, median and share positive.
- Compare each definition with its OWN baseline: the same return on every day
  from its first cluster to the end. Do not use one all-days column, because
  the periods differ.
- Stress test: remove the big crisis episodes from both signals and baseline.
  [ANALYSIS] Calendar years 2008, 2009 and 2020. Also run a stricter version
  that drops any return window running into those years. Say plainly that
  leaving out crises uses hindsight.
- List every event's return one by one. Show the average without the best 3
  AND without the worst 3; showing only one side misleads.
- Placebo: draw the same number of random start days, at least 20 trading days
  apart, from the same period, 1,000 times, with a fixed seed. Report how often
  random dates do at least as well.
- Shifted-calendar test: slide all real start dates together to every other
  point in history, wrapping round. This keeps their bunching, which simple
  random draws do not.
- If a result survives, test it against a harder control: dates when the market
  had fallen just as sharply but the signal did not fire. [ANALYSIS] This was
  suggested and NOT run, so it is still unknown whether the VIX adds anything
  beyond a rebound after a fall.

AUDIT AND VERIFICATION
- Write a second implementation without pandas for spikes, clusters, returns,
  baselines and chance figures, using a different route where possible (for the
  placebo: another seed and plain rejection sampling). Compare automatically.
- Lookahead test: cut the data off at many dates, rerun the real scripts, and
  require identical signals and completed returns up to each cut.
- Boundary test on made-up data with known answers: exactly at and just past
  each threshold, cluster gaps of 20 and 21, entry and exit positions, events
  near and on the last day, the warm-up period.
- Look at every chart and table image before sending it.
- Then write the definitions as a short numbered list in plain English, taken
  from what the code actually does.
- Be clear that a second implementation checks the coding, not my choices.

RE-RUNNING
- One entry script, work/run_all.py, that reads only the saved CSVs, never
  downloads, runs analysis, checks and audit, stops on any failure, writes all
  printed output to results/run_log.txt and uses fixed seeds.
- Give me the exact PowerShell command, using uv.
  [MACHINE] uv run --directory <project folder> --locked --system-certs
  --no-python-downloads work\run_all.py
- Prove it: run twice and compare file hashes, then run from a fresh copy with
  no environment.

TABLES (my standard style)
Navy header #1F3A5F with white bold text, white body, thin grey grid #D0D7DE,
centred text, headline row shaded #FFF1E6, 2200 pixels wide, saved as PNG. Read
values from the result files, never retype them. If I say "the final table" and
more than one could be meant, say which you chose.

HOW TO REPORT
Say honestly whether the effect survives, in plain words, with sample sizes.
Mention how many comparisons were looked at, whether thresholds were chosen with
hindsight, overlap between definitions, worst outcomes, and that costs and tax
are ignored.

LESSONS FROM THE FIRST RUN
- A check that only prints "True/False" is not a check. One verification script
  and the audit did not fail on a mismatch until this was fixed. Exit with an
  error.
- Some quoted figures were only printed, never saved. Save them or log them.
- The first luck check treated random days as unrelated, which ignores
  bunching. The shifted-calendar test was added.
- The chance percentages were not independently recalculated until the audit.
  Verify new figures when you create them.
- Print percentages with a % sign, so 0.07% is not read as 7%.
- Long chained clusters can start well before the main event. [ANALYSIS] The
  20%-rise cluster for COVID starts 2020-01-27.
- From background knowledge, not tested in the data: VIX values before 2003
  were calculated backwards under the current method, so nobody saw them then.

WHAT THE FIRST RUN FOUND [ANALYSIS], data to 2026-12-09
Context only; do not aim to reproduce it. Close-above-30 clusters averaged
1.59% over 5 days against 0.21% for their baseline, and none of 1,000 random
draws matched that. There was no clear 20-day effect. The 60-day effect was
possible but not proven. The other two definitions were weaker.
```

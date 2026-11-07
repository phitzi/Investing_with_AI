# How to check work you cannot read

When you write and run the code yourself, you notice problems as they happen. When an AI assistant writes it, you do not. So the checking has to be deliberate. This is the menu I use, with the pass rule written down before the run.

## Checks that start from the assistant

1. **Make it audit itself, with tests, not only a reread.**
   - Recompute the signal on random days using only the data available up to each day, and compare with the full-data signal (a lookahead test).
   - Rebuild the strategy as a plain day-by-day loop that shares no code with the main script, and compare final values to the cent.
   - Check the internals: each trade's exit equals the next trade's entry, directions alternate, the product of trade returns reproduces the final equity.
   - After any fix, hash the output files before and after to prove that no numbers changed.
2. **Have a fresh session rebuild it from the written rules.** Brand-new session, separate folder, its own environment. Give it the price file and the written definition only, and make sure the definition contains no result (no counts, no final values, no "this never happens"). Compare its answers afterwards.

## Checks that do not depend on the assistant

3. **Re-run it without the assistant.** Ask for one command that re-runs everything from the saved data, offline. Run it yourself in a fresh terminal and compare.
4. **Compare with an outside source.** A few closing prices against another provider. Compare quoted closes: adjusted closes legitimately differ around dividends.
5. **Recompute one number by hand** in a spreadsheet from the saved data. A reader can do this without any code.
6. **Look for known events** that must appear in the results, and run a **placebo test** where a false positive is possible: random dates or shuffled data should show no effect.

## Always say what the checks do not cover

Unless you read the scripts, you are still trusting the assistant's code. If the same model wrote every version, a mistake in the written rules can be shared by all of them. These checks make a silent error much less likely, not impossible.

## Lessons from my first run

- An instruction is not a check. "Never print the key" did not stop the key appearing in an error message.
- Files can be written outside the project folder without being asked.
- A one-day difference in timing changed one result by about 9%. Write the timing convention down.
- A large single-day move deserves a cross-check against a second series before you trust it.
- Read what the assistant writes about itself. In my case a summary contained one claim nobody could verify.

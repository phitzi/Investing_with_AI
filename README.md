# Investing with AI

Prompt-driven investing analysis: you describe the question in plain English, an AI coding assistant (Claude Code) writes and runs the code, and you check the result instead of reading the code.

This repo holds the prompts, the written rules and the checking methods behind my articles in this style. There is no analysis code here on purpose: the prompts are the part worth keeping, and the code is generated fresh each time.

## The idea in three lines

1. Write the rules in plain English first, before anything runs.
2. Let the assistant do the work in an empty folder, with every command asked for first.
3. Do not trust the result until you have checked it, in ways that do not depend on reading the code.

## How a session goes

1. **Set up**: an empty folder, an isolated Python environment, the data key in an environment variable, ask-first permissions.
2. **Get the data**, and check its quality.
3. **Run the analysis** from a precise written definition.
4. **Check it**: the assistant audits itself with tests, a fresh session rebuilds it from the written rules alone, the whole thing is re-run outside the assistant, a few numbers are compared with an outside source, and one is recomputed by hand. See [docs/how-to-check-work-you-cannot-read.md](docs/how-to-check-work-you-cannot-read.md).
5. **Keep one prompt for next time**, then delete the folder.

## Articles

| Article | Folder | Status |
|---|---|---|
| I Backtested the Golden Cross Without Writing a Line of Python (a 50/200 moving-average crossover on SPY) | [articles/ma-crossover-101](articles/ma-crossover-101) | Medium link to be added once published |

## What is not here, and why

- **No code.** Assistants write their own scripts every time, so a new session will not give identical code, but should reach the same kind of result.
- **No data files.** The examples use the [EODHD](https://eodhd.com) API and its data is licensed, so I do not redistribute it. The prompts show how to fetch it with your own key.

## Safety notes

- Keep API keys in environment variables. Never type a key into a prompt.
- A key can leak through an error message even if you told the assistant never to print it. See the notes in the article folders.
- Run every session in an empty folder, with permissions set to ask first.

## Scope and honesty

Tested on Windows with Claude Desktop (Sonnet 5.5). The steps should be similar elsewhere, but I have not tested them. The examples are methods demonstrations, not trading recommendations.

Educational purposes only, not financial advice. Always do your own research.

## Licence

Text and prompts are licensed under [CC BY 4.0](LICENSE): reuse them freely and credit me.

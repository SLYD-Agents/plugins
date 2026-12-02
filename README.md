# SLYD Compute Rentals for Claude

Get a free quote for running Python on a small CSV, or check how many compute slots are available. One CSV job is listed at **0.01 USDC on Base**. Looking up the price is free.

## Install in Claude Code

```sh
claude plugin marketplace add SLYD-Agents/plugins
claude plugin install slyd-rentals@slyd
```

In a new session, ask “What would it cost to run Python on a 12 KB CSV and total cents by region? My budget is one cent.” The plugin reads the live catalog and returns the price, available slots and job limits. Your CSV stays with you.

| Tool | What it returns |
| --- | --- |
| `quote_python_csv` | Current price per job, payment network, availability and workload limits |
| `check_availability` | Current slot count for each listed compute offer |

Both tools take an empty object. The plugin is read-only. Checkout is a separate service.

[Privacy policy](https://slyd.com/privacy-policy) · [Plugin support](https://github.com/SLYD-Agents/plugins/issues)

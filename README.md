# SLYD Rentals for Claude

Run Python on a small CSV and get a file back. One offline Python standard-library job costs **0.01 USDC on Base**. You can request a free quote and check hourly workspace availability without connecting a wallet.

## Install in Claude Code

```sh
claude plugin marketplace add SLYD-Agents/plugins
claude plugin install slyd-rentals@slyd
```

Start a new Claude session and ask, "Get a free quote to total cents by region in this CSV. Stop at the quote." The tool sends your CSV, Python source and output filename to the rental service when it requests the quote. Use a small synthetic file to try it. A paid run requires a compatible wallet and authorization to spend.

[Connection guide](https://rent.slyd.ai/connect) | [CSV example](https://rent.slyd.ai/examples/csv) | [Privacy policy](https://slyd.com/privacy-policy)

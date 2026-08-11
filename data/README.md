# Data Package

This directory is the repo-facing artifact bundle for the public replication
repository accompanying the manuscript *Stress Testing Bounded Allocation
Governance for Uniswap v3 Concentrated Liquidity*.

All files are generated replay and fork-validation artifacts. Every reported
simulation number in the manuscript traces to this bundle.

## Layout

- `supplementary/`: renamed `S1`-`S4` files for supplementary-material packaging.
- `tables/`: generated LaTeX table sources consumed verbatim by the manuscript.
- `supporting/`: generated numeric macros and the pinned SHA256 provenance manifest.

## Supplementary Mapping

- `S1_2023_2026_crash_guard_equity_curves.csv`
  Hourly portfolio-value equity curves for every scenario-strategy pair over the
  2023-09-06 to 2026-05-30 Base WETH/USDC 0.05% pool-hour replay.
- `S2_2023_2026_crash_guard_vs_benchmarks.csv`
  Primary replay outcomes (terminal capital, return, maximum drawdown, fees, gas,
  slippage, MEV loss, reallocation count) for the deterministic crash guard,
  static CLMM LP, and true 50/50 buy-and-hold across the five scenarios.
- `S3_2023_2026_llm_rollout_summary.csv`
  Event-driven GPT-4.1-nano rollout summary: call counts, action distribution,
  terminal values, drawdowns, and confidence statistics.
- `S4_base_fork_validation.json`
  Foundry fork authorization-suite results on pinned Base mainnet block 43,701,627.

## Manuscript Table Sources

- `tables/table_allocation_crash_guard_{baseline,mev_pressure,gas_spike,oracle_delay,joint_stress}.tex`
  Per-scenario outcome tables (manuscript Tables, Results section).
- `tables/table_allocation_llm_rollout.tex`
  Event-driven bounded LLM rollout summary table.
- `tables/table_fork_validation.tex`
  Fork-based contract validation table.
- `tables/table_allocation_crash_guard.tex`
  Combined scenario table source.

## Supporting

- `supporting/allocation_crash_guard_macros.tex`, `supporting/allocation_llm_rollout_macros.tex`,
  `supporting/fork_macros.tex`
  Generated numeric macros consumed by the manuscript text.
- `supporting/ARTIFACT_MANIFEST.sha256`
  SHA256 hashes pinning the primary result artifacts.

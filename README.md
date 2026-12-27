# Ahmet Salim Bilgin

Quantitative developer in London, working on market data, trading systems and market microstructure research. I like building things end to end, from collecting the data and checking it against its source to the tools people use it through. Mostly in Python, and in Rust for NautilusTrader.

Before this, eight years founding and building FinBrain, an alternative data platform used in research by quantitative funds.

## Open source

**[NautilusTrader](https://github.com/nautechsystems/nautilus_trader)**, an open-source trading engine with a Rust core. I look for places where its order book differs from the exchange's own queue. The Kraken bugs came from checking the book against the exchange's checksums on feeds I recorded, and the CME one from checking it against the exchange's fills.

- [#5421](https://github.com/nautechsystems/nautilus_trader/pull/5421). Kraken sends an order to the back of the queue when its size goes up, but the adapter kept its place. The fix removed 99.8% of full order-book resyncs. Released in 2.0.0rc8.
- [#5673](https://github.com/nautechsystems/nautilus_trader/pull/5673). Kraken queues each price level by order timestamp, not by arrival. The fix puts orders in Kraken's queue order and cut checksum failures from 9.2% of book updates to zero, with almost no extra messages. Released in 2.0.0rc10.
- [#6016](https://github.com/nautechsystems/nautilus_trader/pull/6016). CME sends an order to the back of the queue when it grows or when an iceberg order refills, but the Databento adapter kept its place. The fix cut queue-order mismatches by 99% across 1.86 million price levels in S&P 500, Nasdaq, oil and gold futures. Merged in December 2026.

## Research

[Does Regime Awareness Survive Adverse Selection? Optimal Quoting in Simulation and Against Recorded Trades](https://ssrn.com/abstract=7534398). A working paper on market making under realistic fills, tested against 1.24 billion recorded trades. The edge seen in simulation disappeared once fills came from recorded trades, a loss traced to adverse selection rather than latency. Presented as a poster at the CFM-Imperial workshop, Imperial College London, November 2026.

## Earlier work

**FinBrain** (2018 to 2026), an alternative data platform I founded and led. It had eight institutional datasets with more than 10 million records and up to 20 years of history, collected mostly from US government systems and kept as point-in-time records, so that backtests do not look ahead. The pipelines were in Python on AWS. The API closed in December 2026, and two public packages remain for reference.

- [finbrain-python](https://github.com/ahmetsbilgin/finbrain-python). The Python SDK, with sync and async clients, automatic retries and results as pandas DataFrames. Tested in CI and released to [PyPI](https://pypi.org/project/finbrain-python/) from Git tags.
- [finbrain-mcp](https://github.com/ahmetsbilgin/finbrain-mcp). An MCP server that gave AI agents access to the same data through 33 tools, built on the SDK. Tested in CI on Python 3.10 to 3.14 and released to [PyPI](https://pypi.org/project/finbrain-mcp/) the same way.

Also at FinBrain, automated trading systems for US equities and for crypto grid trading, licensed to clients from more than 15 countries.

## Education

- **MSc Quantitative Finance with Data Science** (Distinction), Birkbeck, University of London, 2024 to 2025
- **BSc Electrical and Electronics Engineering**, Boğaziçi University, Istanbul, 2009 to 2014

[LinkedIn](https://www.linkedin.com/in/ahmetsbilgin/)

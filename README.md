# Ahmet Salim Bilgin

Quantitative developer in London, working on market data, trading systems and market microstructure research.

Before this, eight years founding and building FinBrain, an alternative data platform used in research by quantitative funds. MSc Quantitative Finance with Data Science (Distinction), Birkbeck, University of London.

## Now

Recording Kraken L3 data for research on queue position.

## Open source

**[NautilusTrader](https://github.com/nautechsystems/nautilus_trader)**, an open-source trading engine with a Rust core. I look for places where its order book differs from the exchange's own queue. The Kraken bugs came from checking the book against the exchange's checksums on feeds I recorded, and the CME one from checking it against the exchange's fills.

- [#5421](https://github.com/nautechsystems/nautilus_trader/pull/5421). Kraken sends an order to the back of the queue when its size goes up, but the adapter kept its place. The fix removed 99.8% of full order-book resyncs. Released in 2.0.0rc8.
- [#5673](https://github.com/nautechsystems/nautilus_trader/pull/5673). Kraken queues each price level by order timestamp, not by arrival. The fix puts orders in Kraken's queue order and cut checksum failures from 9.2% of book updates to zero, with almost no extra messages. Released in 2.0.0rc10.
- [#6016](https://github.com/nautechsystems/nautilus_trader/pull/6016). CME sends an order to the back of the queue when it grows or when an iceberg order refills, but the Databento adapter kept its place. The fix cut queue-order mismatches by 99% across 1.86 million price levels in S&P 500, Nasdaq, oil and gold futures. Merged in December 2026.

## Research

[Does Regime Awareness Survive Adverse Selection? Optimal Quoting in Simulation and Against Recorded Trades](https://ssrn.com/abstract=7534398). A working paper on market making under realistic fills, tested against 1.24 billion recorded trades. Presented as a poster at the CFM-Imperial workshop, Imperial College London, November 2026.

## Also

[finbrain-python](https://github.com/ahmetsbilgin/finbrain-python) and [finbrain-mcp](https://github.com/ahmetsbilgin/finbrain-mcp), the Python SDK and MCP server for the FinBrain alternative data API.

[LinkedIn](https://www.linkedin.com/in/ahmetsbilgin/)

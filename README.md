# Ahmet Salim Bilgin

Quantitative developer in London, working on market data, trading systems and market microstructure research.

Before this, eight years founding and building FinBrain, an alternative data platform used in research by quantitative funds. MSc Quantitative Finance with Data Science (Distinction), Birkbeck, University of London.

## Now

Fixing how NautilusTrader's Databento adapter handles modified CME orders, written in Rust, so that orders which lose their priority move to the back of the queue in the L3 book. The fix is in review as [#6016](https://github.com/nautechsystems/nautilus_trader/pull/6016). Recording Kraken L3 data for research on queue position.

## Open source

**[NautilusTrader](https://github.com/nautechsystems/nautilus_trader)**, an open-source trading engine with a Rust core. I found both bugs by checking its Kraken Level 3 order book against the exchange's own checksums on feeds I recorded.

- [#5421](https://github.com/nautechsystems/nautilus_trader/pull/5421). Kraken sends an order to the back of the queue when its size goes up, but the adapter kept its place. The fix removed 99.8% of full order-book resyncs. Released in 2.0.0rc8.
- [#5673](https://github.com/nautechsystems/nautilus_trader/pull/5673). Kraken queues each price level by order timestamp, not by arrival. The fix puts orders in Kraken's queue order and cut checksum failures from 9.2% of book updates to zero, with almost no extra messages. Released in 2.0.0rc10.

## Research

[Does Regime Awareness Survive Adverse Selection? Optimal Quoting in Simulation and Against Recorded Trades](https://ssrn.com/abstract=7534398). A working paper on market making under realistic fills, tested against 1.24 billion recorded trades. Presented as a poster at the CFM-Imperial workshop, Imperial College London, November 2026.

## Also

[finbrain-python](https://github.com/ahmetsbilgin/finbrain-python) and [finbrain-mcp](https://github.com/ahmetsbilgin/finbrain-mcp), the Python SDK and MCP server for the FinBrain alternative data API.

[LinkedIn](https://www.linkedin.com/in/ahmetsbilgin/)

# About Wickra ZK

Zero-knowledge, on-chain-verifiable backtest performance — without revealing your data or your strategy.

## What it does

Wickra ZK runs a deterministic Wickra backtest inside a zero-knowledge circuit and produces a proof that a stated result was reached — without publishing the strategy specification or the underlying data.

## Why it exists

The two things people want from a track record are in tension: it should be checkable, and the edge behind it should stay private. A proof resolves the tension instead of trading one away.

## Open source

The compiled guest is committed to
[wickra-lib/wickra-zk](https://github.com/wickra-lib/wickra-zk), and a CI job rebuilds it
from source and fails on a single differing byte. License:
[MIT](https://github.com/wickra-lib/wickra-zk/blob/main/LICENSE-MIT) or
[Apache-2.0](https://github.com/wickra-lib/wickra-zk/blob/main/LICENSE-APACHE).

## Disclaimer

A valid receipt vouches for a past computation, not for the trader behind it.
The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.

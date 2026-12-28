---
layout: home
title: "Wickra ZK — prove a backtest in zero knowledge"
titleTemplate: false

hero:
  name: "Wickra ZK "
  text: "Prove it without showing it."
  tagline: "Zero-knowledge, on-chain-verifiable backtest performance — without revealing your data or your strategy."
  image:
    src: /wickra-mark.svg
    alt: "Wickra ZK"
    width: 320
    height: 320
  actions:
    - theme: brand
      text: View on GitHub
      link: https://github.com/wickra-lib/wickra-zk
    - theme: alt
      text: How it works
      link: /about

features:
  - icon: 🕶️
    title: "The strategy stays private"
    details: "The proof establishes that a backtest with a given result was run, without disclosing the specification that produced it or the data it ran over."
  - icon: ⛓️
    title: "Verifiable on-chain"
    details: "The verification step is cheap enough to run where the claim matters, rather than requiring the verifier to trust a report."
  - icon: 🔁
    title: "Deterministic underneath"
    details: "A zero-knowledge proof is only as meaningful as the computation it covers. The one underneath is the deterministic Wickra engine, whose output is reproducible by construction."
  - icon: ⚙️
    title: "Built on the core"
    details: "The same engine and the same 495 indicators as the rest of the stack."
---

<script setup>
const installTabs = [
  { label: 'Python', lang: 'bash', code: 'pip install wickra-zk' },
  { label: 'Node', lang: 'bash', code: 'npm install wickra-zk' },
  { label: 'Rust', lang: 'bash', code: 'cargo add wickra-zk-host' },
  { label: 'WASM', lang: 'bash', code: 'npm install wickra-zk-wasm' },
  { label: 'C', lang: 'bash', code: '# prebuilt header + library from GitHub releases:\n# github.com/wickra-lib/wickra-zk/releases' },
  { label: 'C#', lang: 'bash', code: 'dotnet add package Wickra.Zk' },
  { label: 'Go', lang: 'bash', code: 'go get github.com/wickra-lib/wickra-zk-go' },
  { label: 'Java', lang: 'xml', code: '<!-- Maven Central -->\n<dependency>\n  <groupId>org.wickra</groupId>\n  <artifactId>wickra-zk</artifactId>\n  <version>0.2.4</version>\n</dependency>' },
  { label: 'R', lang: 'r', code: 'install.packages("wickrazk", repos = "https://wickra-lib.r-universe.dev")' },
]
</script>

## Install

Every native package proves and verifies. The WASM one only verifies: the prover is a
RISC Zero program and needs a real machine, a receipt can be checked in a browser tab.

<InstallTabs :tabs="installTabs" />

How a proof is made and checked, language by language: [API pages](/api/rust).

## Built on the Wickra core

Inside the zkVM guest runs [`wickra-backtest`](https://github.com/wickra-lib/wickra-backtest)
itself, over the indicators of [`wickra-core`](https://github.com/wickra-lib/wickra), and the
report is hashed the way [`wickra-proof`](https://github.com/wickra-lib/wickra-proof) hashes it.
What the receipt attests is that very computation, not a model of it.

> A proof says a backtest had this result. It does not say the strategy will repeat it.
> The [Wickra disclaimer](https://wickra.org/about#disclaimer) applies.

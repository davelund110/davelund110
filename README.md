# Dave Lund ⚡

I build on the Lightning Network for Bitcoin (BIP-110, BLAKE2b, XBT). I run LNrank, an explorer indexing every node and channel, and contribute Lightning protocol improvements across specifications and implementations, including LND and Core Lightning.

[![LNrank](https://lnrank.com/badge/network-small.svg)](https://lnrank.com)

## Current focus

| Area | What I'm doing |
|---|---|
| Explorer | [LNrank](https://lnrank.com): every node and channel on a graph, rings and a world map. Nodes ranked by capacity, connections and centrality; opens, closes, splices and fee changes as they happen; and how much a payment can move across the network |
| Spec | `option_independent_secrets` ([lightning-blake2b/bolts#17](https://github.com/lightning-blake2b/bolts/pull/17)): a node's channel secrets no longer have to come from a single seed, so a node can be run by several signers (K-of-N) instead of one machine. Peers without it keep working as before |
| lnd | Independent secrets in [Lightning Fork](https://github.com/paulscode/lightning-fork) ([#7](https://github.com/paulscode/lightning-fork/pull/7)): merged and released. Turn it on with `protocol.independent-secrets=true` |
| Core Lightning | Independent secrets ([privkeyio/lightning#48](https://github.com/privkeyio/lightning/pull/48), open) and a splice fix ([#110](https://github.com/privkeyio/lightning/pull/110)) |
| Tests | [independent-secrets-interop](https://github.com/davelund110/independent-secrets-interop): Core Lightning and lnd against each other on a BLAKE2b regtest, nine scenarios, cheating included: the honest node takes the cheater's balance |

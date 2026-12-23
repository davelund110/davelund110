# Dave Lund ⚡

I build on Bitcoin. I run LNrank, an explorer indexing every Lightning node and channel, contribute Lightning protocol improvements across specifications and implementations, including LND and Core Lightning, and propose consensus changes.

[![LNrank](https://lnrank.com/badge/network-small.svg)](https://lnrank.com)

## Draft BIPs

| BIP | What it does | Code |
|---|---|---|
| [OP_CHECKTEMPLATEVERIFY in tapscript](https://github.com/davelund110/bips/blob/bip-tapscript-ctv/bip-tapscript-ctv.mediawiki) | CTV in tapscript only, so Ark users can receive payments while offline without trusting anyone | [Knots](https://github.com/davelund110/bitcoin/tree/29.x-knots-ctv-bip8) |
| [Remove OP_RETURN outputs](https://github.com/davelund110/bips/blob/bip-remove-op-return/bip-remove-op-return.mediawiki) | Makes new OP_RETURN outputs invalid. Only the witness commitment in the coinbase stays | [Knots](https://github.com/davelund110/bitcoin/tree/29.x-knots-remove-op-return) |
| [Permanent 6-month rolling coinbase maturity](https://github.com/davelund110/bips/blob/bip-permanent-coinbase-maturity/bip-permanent-coinbase-maturity.mediawiki) | Keeps the 6-month rolling coinbase maturity after the rules of BIP 110 end | [Knots](https://github.com/davelund110/bitcoin/tree/29.x-knots-permanent-coinbase-maturity) |

All three activate by BIP 8-style miner signaling, with mandatory signaling at the end. Discussion is on the [bitcoin-devel mailing list](https://groups.google.com/g/bitcoin-devel).

## Lightning

| Area | What I'm doing |
|---|---|
| Explorer | [LNrank](https://lnrank.com): every node and channel on a graph, rings and a world map. Nodes ranked by capacity, connections and centrality; opens, closes, splices and fee changes as they happen; and how much a payment can move across the network |
| Spec | `option_independent_secrets` ([lightning-blake2b/bolts#17](https://github.com/lightning-blake2b/bolts/pull/17)): a node's channel secrets no longer have to come from a single seed, so a node can be run by several signers (K-of-N) instead of one machine. Peers without it keep working as before |
| lnd | Independent secrets in [Lightning Fork](https://github.com/paulscode/lightning-fork) ([#7](https://github.com/paulscode/lightning-fork/pull/7)): merged and released. Turn it on with `protocol.independent-secrets=true` |
| Core Lightning | Independent secrets ([privkeyio/lightning#48](https://github.com/privkeyio/lightning/pull/48), open) and a splice fix ([#110](https://github.com/privkeyio/lightning/pull/110)) |
| Tests | [independent-secrets-interop](https://github.com/davelund110/independent-secrets-interop): Core Lightning and lnd against each other on a BLAKE2b regtest, nine scenarios, cheating included: the honest node takes the cheater's balance |

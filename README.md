# crd
`crd` is set of indexers, block explorers, and command line wallets that implement the Credinals protocol for tracking atoms (the smallest unit of DCR) and inscriptions.

Credinals inscriptions are just BLAKE3 hashes with a `crd` prefix and version number, totalling 36 bytes per inscription.

Matching data can optionally be fetched from Bitcoin Ordinals using a dedicated indexer. Credinals hash-based inscriptions can be created independently of the Bitcoin side, with the option to inscribe matching data on Bitcoin later if needed. Since the Credinals hashes ensure data integrity, a full bitcoin node is *not* required for running this fetching indexer. This makes it easy for Credinals explorers to display data to users.

Fetching data from Bitcoin lets Credinals reuse the massive amount of existing Bitcoin inscription data without extra on-chain cost - just inscribe a matching hash on Decred.

For inscribing files that are not present on Bitcoin yet, a file corresponding to the Credinal hash can be inscribed on Bitcoin at any time. Credinal inscriptions with no matching data on Bitcoin are simply displayed as blank, until the matching data appears.

Since tracking atoms requires complex and heavy indexing, the Credinals client also offers a 'sparse' indexer, which allows for creating and transfering inscriptions without the atom index, simply by tracking utxo history from the moment each inscription was created. The only downside of this is that users of the sparse indexer won't be able to tell which specific sat number their inscriptions are inscribed on. But this is insignificant for most users. Syncing the sparse indexer takes only a few minutes (or less) and uses almost no disk space. Combined with the small Decred chain size, it allows running sparse indexers on cheap VPS servers.

Relying on op_return instead of witness data should also allow the sparse indexer to be fully compatible with SPV wallets, greatly simplifying the onboarding process.

---

One of the core motivations for Credinals is incentivizing “rare atom hunting” via StakeShuffle++ and market-maker bots on the DCR/BTC pair on DCRDEX (extracting rare sats/atoms from both sides of the order book while increasing liquidity).

Credinals can also be used as meaningful gifts in giveaways or simply as a fun creative outlet.

The negative aspects of Ordinals known from Bitcoin are carefully minimized.

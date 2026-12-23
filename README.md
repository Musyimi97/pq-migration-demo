# Post-quantum cryptography for on-chain assets

A single-page showcase of three related projects on making on-chain assets survive the day
quantum computers break today's signatures.

**Live:** https://musyimi97.github.io/pq-migration-demo/

- **Quantum-safe titled assets** — a crypto-agile registry with an on-chain SLH-DSA (FIPS 205)
  verifier: migrate an asset's controlling signature ECDSA → hybrid → post-quantum without its
  on-chain identity ever changing. The interactive "title instrument" on the page runs this live.
- **Post-quantum smart accounts** — [pq-account-abstraction](https://github.com/Musyimi97/pq-account-abstraction)
  (MIT): ERC-4337 accounts owned by a post-quantum key, or by both keys during the transition.
- **Quantum-exposure auditor** — [quantum-exposure-auditor](https://github.com/Musyimi97/quantum-exposure-auditor)
  (MIT): Slither-based static analysis that flags quantum-vulnerable cryptography, as JSON + SARIF + a CI gate.

Self-contained static page, no build step. Deploys to GitHub Pages.

— Collins Musyimi ([@Musyimi97](https://github.com/Musyimi97))

# Hypershell SDLC checker (public distribution)

This is a checked, derived copy of the one canonical checker maintained in the private `X1pheR/hypershell-infrastructure` repository, not a second checker implementation.

- Canonical source: `57e9d5cd8638e59800f5b0ddbcf771591186a62f`
- License: MIT, included in the script
- Runtime: Python 3.12+ and Git, no pip dependencies for the public mode

Verify `sha256sum -c SHA256SUMS`, then run `python3 sdlc-conformance.py --public-repo /path/to/checkout --json`.

Exit 0: static public patch register passes; exit 1: fail-closed finding; exit 2: invalid invocation. The source-owned `pr_state` field is not live GitHub evidence. This checker does not verify release inclusion, private ADRs, source/runtime parity or production. Private exception metadata is never distributed. Pin an immutable `resources` commit plus this artifact SHA-256 before use; subsequent artifacts must be produced from the canonical infrastructure owner.

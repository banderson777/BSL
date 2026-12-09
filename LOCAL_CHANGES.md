# Local integration modifications

This Bundle Protocol Security Library tree contains modifications maintained by banderson777 for
https://github.com/banderson777/bpsec-bplib-integration .
Original upstream: https://github.com/NASA-AMMOS/BSL
Original integration base: `61d3473ea0cff8a27954575edcd082ae824479c5`

Latest merged upstream main: `e8aa0cb1a1cb4c0a413dd007e1a5c336b2ec6261`.

Original copyright/license notices are retained. Modified file notices and this
manifest identify local work; commit history records the exact changes. Detailed
fix reviews, regression tests and validation evidence live in the main integration
repository's docs/ directory. This branch supports the native integration lab.

## Differences from the latest merged upstream

- `src/bsl/crypto/CryptoInterface.c` uses the OpenSSL cipher name in both
  initialization error messages. The cipher descriptor is an opaque object.
- `src/bsl/crypto/CryptoInterface.h` documents signing and verification key
  ownership and buffer direction.
- Local security-context, data ownership, Mock BPA decoder and policy parser
  changes reside under `src/bsl/{default_sc,front,mock_bpa,sample_pp}`.
  Focused regressions are in `test/test_DefaultSecurityContext.c` and
  `test/test_DynamicMemCbs.c`.

Use `git diff e8aa0cb..HEAD` for the complete fork delta. The integration
repository records the BSL-docs baseline and endpoint policy separately.

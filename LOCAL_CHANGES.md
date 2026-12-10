# Local integration modifications

This Bundle Protocol Security Library tree contains modifications maintained by banderson777 for
https://github.com/banderson777/bpsec-bplib-integration .
Original upstream: https://github.com/NASA-AMMOS/BSL
Upstream base commit: `61d3473ea0cff8a27954575edcd082ae824479c5`

Original copyright/license notices are retained. Modified file notices and this
manifest identify local work; commit history records the exact changes. Detailed
fix reviews, regression tests and validation evidence live in the main integration
repository's docs/ directory. This branch supports the native integration lab.

## Modified and added source/configuration

- `src/bsl/sample_pp/PolicyParser.c`
- `src/bsl/mock_bpa/decode.c`, `src/bsl/mock_bpa/encode.c` and
  `test/test_MockBPA_Codecs.c` support the integer-zero SSP for `dtn:none`.

`LOCAL_CHANGES.md` is also added for attribution. Source changes were reviewed and
tested in the integration project; recorded historical validations refer to their
pinned source snapshots. Publication adds attribution notices and Git packaging
without changing the tested program logic.

# Changelog

## 2026-12-24

- Declared the published Metadata contract (`^1`, optional) in place of an unpublished dependency, and removed Metadata from gap G-05.
- Corrected the Publisher binding against Publisher's code: title and locale belong to the document envelope, each type has the single field `definition`, create and save carry the address and summary, list filtering is narrowed, and gaps G-01, G-03 and G-07 state what Publisher does not yet support.
- Added the `publisher` composition options for the page address, approval and scheduling.
- Published the complete target public contract, reconciled with the accepted Template Engine contract and the published provider contracts, with open provider gaps recorded.
- Added the capability and infrastructure-requirement declarations and repository documentation.
- Kept the UUID Generator dependency binding unchanged in substance.

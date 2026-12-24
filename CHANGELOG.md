# Changelog

Entries record changes to the target contract and repository preparation. Nothing has been implemented or released; package version `0.0.0`.

## Unreleased

- Completed the target contract additively: built-in component schemas and starter patterns, public component and renderer interfaces, HTTP request shapes, check order, concurrency and retry rules, validation rules, port obligations, substitute vectors, interaction table and provider contributions.
- Replaced the opaque Publisher receipt type with named projections and added `validateCandidate`, `resolveContext`, `renderers`, `Context.breadcrumb` and the record in `getDefinition`.
- Recorded provider gaps G-08 to G-12, including that Publisher does not track links inside definitions.
- Adopted newly published provider facets, all optional or additive: Publisher's editorial facet (`publisher.editorial`, `Query.order`, delete acknowledgements), Content Editor's field facet, UI's `UiRichText` and Metadata discovery (`metadata` port, `metadata-assigned` projection). Added `definitionReferences`, rich-text `references` on render nodes and `publisherPermissionMappings`; reconciled diagnostics with Logging's producer facet.
- Closed gaps G-04, G-07, G-10 and G-12 and parts of G-03 and G-05 at contract level; each open gap now states the provider change it needs.
- Added `toolchain.json`, declared ports in `capability.json`, and provisioned the shared contributor, security, agent, Git, editor and Node files.

## 2026-12-24

- Corrected the Publisher binding against Publisher's code: title and locale belong to the document envelope, each type has the single field `definition`, create and save carry the address and summary, list filtering is narrowed, and gaps G-01, G-03 and G-07 state what Publisher does not yet support.
- Added the `publisher` composition options for the page address, approval and scheduling.
- Published the complete target public contract, reconciled with the accepted Template Engine contract and the published provider contracts, with open provider gaps recorded.
- Added the capability and infrastructure-requirement declarations and repository documentation.
- Kept the UUID Generator dependency binding unchanged in substance.

# Page Builder

> Developed with AI assistance under the [Nuxt Layers development protocol](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md).

Page Builder composes accessible responsive pages, templates, reusable sections and navigation menus from registered components and authorised data, and renders them without the editor. Publisher stores and publishes the definitions; Template Engine evaluates typed expressions. Page Builder owns no records or infrastructure.

## Status

**Target contract only.** No implementation, package release or verified runtime exists, so it cannot yet be installed. Consumers can build against the [public contract](CONTRACT.md) with substitutes (§13). Provider gaps (§11) block saved publishing and some optional features.

## Capabilities

- Visual editor, previews and menu editor, embeddable or as mounted screens.
- Pure validation, editing, comparison and pattern instantiation.
- Server rendering and navigation resolution without editor code.
- Trusted component registration, portable import and export, quality findings.

## Requirements and integration

Node.js 26 and Nuxt 4; see [`toolchain.json`](toolchain.json). The host extends the layer, calls `composePageBuilder` once with the modes and ports it needs (§2) and keeps routes, shell, identity and access. Every mode requires Error Normalisation; presentation modes need Theme Manager and UI; managed authoring needs Publisher, Authorisation and a trusted caller. Other providers are optional or conditional (§8). No database or other infrastructure of its own.

## Documents

- [Public contract](CONTRACT.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)

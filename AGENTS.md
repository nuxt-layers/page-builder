# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

**Purpose.** Page Builder is a presentation kit that composes accessible responsive pages, templates, reusable sections and navigation menus from registered components and authorised data, and renders them without the editor. [CONTRACT.md](CONTRACT.md) and the approved design (*Approved Page Builder design* in [RESOURCES.md](RESOURCES.md)) are the canonical records; the code is built from them.

**Status.** Target contract only: no implementation, package or verification exists. State that wherever it matters and never present target behaviour as released.

**Boundaries.**

- Own the composition and menu schemas, registration, layout, binding declarations, editing, quality analysis, rendering and navigation resolution. Own no durable records and no infrastructure.
- Publisher stores and publishes every definition; Template Engine evaluates every expression. Add no second store, document CRUD route, parser, permission system, theme or media library.
- No custom HTML, CSS or script, uploaded plugins or persistent browser storage.
- Refuse an operation whose provider gap (§11) is open. Never work around it, and never ship a mock as a production provider.

**Implementation.** Keep framework-independent code in `shared/` and export it through `core` and `contracts`; Vue code in `app/`; Nitro code in `server/`. The renderer and navigation exports load no editor code. Public entry points are only those in CONTRACT.md §2.

**Contract obligations.** Change CONTRACT.md, `capability.json`, `infrastructure-requirements.json` and CHANGELOG.md in the same pull request as the behaviour. Preserve accepted exports, models, error meanings and limits; a breaking change needs a new version and a reviewed migration. Keep §5 numbered as the Template Engine binding, which its contract cites.

**Verification.** Implement against §15 (PB-C01 to PB-C10) and the §13 vectors, test first where practical, including denial, isolation, unavailable-provider, conflict and limit cases. Accessibility needs WCAG 2.2 AA and ATAG 2.0 AA evidence and owner visual approval.

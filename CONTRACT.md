# Page Builder public contract

**Summary:** Page Builder composes accessible responsive pages, templates, reusable sections and navigation menus from registered components and authorised data, and renders them without the editor. Publisher stores and publishes every definition. This document is the integration handover for consumers, implementers and test substitutes.

| Item | Declaration |
|---|---|
| Lifecycle | **Target contract.** No implementation, package release or verification |
| Artefact | `page-builder`, presentation kit; owns no durable records |
| Package | `@nuxt-layers/page-builder`; package metadata target `0.0.0` |
| Contract | `PageBuilder`, `1.0.0-target` (compatibility 1) |
| Canonical records | Approved Page Builder conceptual record (see [Resources](RESOURCES.md)) and this document |
| Runtime | Node.js 26 LTS and evergreen Chromium, Firefox and WebKit supporting ES2022. Nuxt 4 for the layer |
| Infrastructure | None of its own |

"Must", "refuses" and "never" are requirements on a conforming implementation. §11 lists the places where a provider contract does not yet support a requirement. Each affected operation is **refused** until the gap closes; nothing is faked.

## 1. Purpose and ownership

Page Builder owns the composition and menu schemas, component registration and admission, layout, binding declarations, editing interaction, quality analysis, rendering and navigation resolution. It owns no content of other domains and no durable records.

| Responsibility outside Page Builder | Owner |
|---|---|
| Saved drafts, revisions, publication, addresses, scheduling, retention, deletion | Publisher (approval procedures: Workflow) |
| Themes, generic primitives, formatted-field editing, safe text format | Theme Manager, UI, Content Editor, Rich Text |
| Expression language, type checking and evaluation | Template Engine |
| Asset identity, variants, rights, scanning, bytes | Media, Content Security, Storage |
| Authoritative data, discovery, classification, transactions | Source artefacts, Search, Metadata |
| Identity, access, policy, privacy, legal restriction | IAM owners, Privacy, Legal Compliance |
| Domains, routes, application shell, head and crawler output | Host, Site Hosting, SEO |
| Diagnostics, evidence, signals, reports, translations | Logging, Audit, Observability, Reporting, Localisation |

Excluded: custom HTML, CSS or script; uploaded plugins; code generation; a media library; a commerce or calculation engine; an authorisation system; simultaneous canvas collaboration; visitor tracking. No database, worker, outbox or persistent browser storage.

## 2. Install and compose

```json
"@nuxt-layers/page-builder": "github:nuxt-layers/page-builder#master"
```

This is the intended installation once an accepted implementation exists.

| Entry point | Contains | Loads editor code |
|---|---|---|
| `@nuxt-layers/page-builder` | Nuxt layer: screens, routes, components | Only in `authoring` mode |
| `…/core` | Pure validation, editing, comparison and instantiation; no Nuxt, network or storage | No |
| `…/render` | Renderer and navigation resolution | No |
| `…/server` | `composePageBuilder` and server operations | No |
| `…/contracts` | Types, limits, error catalogue, permissions, declarations | No |
| `…/presentation.css` | Layout classes using Theme Manager vocabulary only | No |

No other import path is public. One call composes the selected modes; capability-specific host integration must stay within 50 lines.

```ts
import { composePageBuilder } from '@nuxt-layers/page-builder/server'

export default defineNitroPlugin(async () => {
  await composePageBuilder({
    modes: ['authoring', 'delivery', 'navigation'],
    ports: hostPorts,            // §8; only those the selected modes need
    components: hostComponents,  // optional trusted registrations
    projections: hostProjections,
    actions: hostActions,
    settings: fixedSettings      // only when no Configuration port is composed
  })
})
```

```ts
export interface CompositionOptions {
  modes: readonly ('core' | 'authoring' | 'delivery' | 'navigation')[]
  ports: Partial<PageBuilderPorts>                                             // §8
  components?: readonly ComponentRegistration[]; projections?: readonly ProjectionDescriptor[]
  actions?: readonly ActionDescriptor[]; settings?: Readonly<Record<string, Json>>
  publisher?: {                                                               // §4.2
    pageAddress?: { base: string; pattern: 'slug' | 'date-slug' }              // default '' and 'slug'
    approval?: boolean; scheduling?: boolean                                   // default false
  }
}
export interface Composition { registry: RegistryView; publisherTypes: readonly unknown[]; readiness: Readiness }
export interface Readiness { modes: Readonly<Record<string, boolean>>; publishing: boolean; expressions: boolean
  unavailable: readonly Token[] }
export declare function composePageBuilder(options: CompositionOptions): Promise<Composition>
export declare class PageBuilderCompositionError extends Error { readonly code: ErrorCode }
```

The discovery interfaces are those listed in [`capability.json`](capability.json).

| Mode | Requires (all modes: Error Normalisation, a registry) | Offers |
|---|---|---|
| `core` | Nothing further; caller-owned values only | Validate, edit, compare, instantiate |
| `authoring` | Publisher, `resolveCaller`, `resolveScope`, `decide`, UUID Generator, Theme Manager, UI, Clock, settings | Screens, save, preview, transfer, HTTP API |
| `delivery` | Theme Manager, UI; Publisher for published content; `decide` for protected content | Render |
| `navigation` | As `delivery` | Menu and breadcrumb resolution |

Expression-enabled definitions additionally require Template Engine in every mode that validates, previews or renders them. A `delivery` composition may render only explicitly trusted static definitions without Publisher or `decide`, provided they have no protected data, bindings or publication claim. A missing required port throws `PageBuilderCompositionError` at composition; there is no in-memory or permissive fallback. Registrations are fixed at composition: identical contributions de-duplicate; the same key and version with different content, or a missing renderer, refuses activation.

## 3. Models

All values are closed JSON records: unknown properties, prototype keys (`__proto__`, `constructor`, `prototype`), accessors, cycles and non-finite numbers are rejected. The exports of `…/contracts`:

```ts
export type Uuid = string        // canonical lower-case
export type Token = string       // ^[a-z][a-z0-9]*(-[a-z0-9]+)*$, 1–64
export type Locale = string      // canonical BCP 47
export type Json = null | boolean | number | string | readonly Json[] | { readonly [key: string]: Json }
export type Kind = 'page' | 'template' | 'section' | 'menu'

export type ValueType = (
  | { kind: 'string'; maxLength?: number; options?: readonly string[]
      format?: 'plain' | 'token' | 'safe-url' | 'reference' | 'rich-text'; profile?: 'inline' | 'block' | 'document' }
  | { kind: 'boolean' }
  | { kind: 'number'; integer?: boolean; min?: number; max?: number }
  | { kind: 'list'; item: ValueType; maxItems?: number }
  | { kind: 'record'; fields: Readonly<Record<Token | 'date-time', FieldType>> }
) & { nullable?: boolean }
export interface FieldType { type: ValueType; optional?: boolean }

export type Definition =
  | { schemaVersion: 1; kind: 'page'; root: CompositionNode; delivery: Delivery; metadata?: PageMetadata }
  | { schemaVersion: 1; kind: 'template' | 'section'; root: CompositionNode; parameters: readonly Parameter[] } // 0–32
  | { schemaVersion: 1; kind: 'menu'; menu: MenuDefinition }

export interface Delivery {
  mode: 'static' | 'parameterised' | 'dynamic' | 'personalised'
  routeName?: Token; parameters: readonly Parameter[]                          // 0–16
}
export interface Parameter { key: Token; type: ValueType; required: boolean; default?: Json }
export interface PageMetadata { title?: string; description?: string; noIndex?: boolean; imageAssetId?: string } // ≤120, ≤320

export interface CompositionNode {
  id: Uuid
  component: { key: Token; version: number }
  props: Readonly<Record<Token, Json>>
  slots: Readonly<Record<Token, readonly CompositionNode[]>>
  layout: Layout
  bindings?: readonly Binding[]                                                // 0–16, one per property
  reference?: PinnedRef                                                        // reusable-section nodes only
  accessible?: { label?: string; description?: string; decorative?: boolean; headingLevel?: 1|2|3|4|5|6; alternativeText?: string }
}
export interface Layout { base: LayoutRule; compact?: Partial<LayoutRule>; medium?: Partial<LayoutRule>; wide?: Partial<LayoutRule> }
export interface LayoutRule {
  flow: 'stack' | 'row' | 'grid'; columns?: number; span?: number              // 1–12
  align?: 'start' | 'centre' | 'end' | 'stretch'; wrap?: boolean
  gap?: Token; padding?: Token; margin?: Token                                 // theme tokens, never negative
  width?: 'auto' | 'full' | Token; order?: number; visibility?: 'visible' | 'hidden'
}

export type Selector = { kind: 'literal'; value: Json } | { kind: 'route-parameter'; name: Token }
export interface Binding {
  id: Uuid; property: string                                                   // declared property path
  source: { key: Token; version: number }
  selector: Readonly<Record<Token, Selector>>
  field: string                                                                // permitted dot path of tokens
  expression?: TemplateExpression
  missingPolicy: 'omit-block' | 'safe-placeholder'
}
export interface TemplateExpression {
  profile: 'liquid-restricted-v1'
  formattingRevision: string                                                   // from the engine profile
  source: string                                                               // ≤4096 UTF-8 bytes
  expectedType: ValueType
}
export interface PinnedRef {
  documentId: Uuid; version: number; digest?: string; locale: Locale
  parameters?: Readonly<Record<Token, Json>>                                   // 0–32
}

export interface MenuDefinition {
  placement: 'header' | 'footer' | 'sidebar' | 'context' | 'breadcrumb'
  label: string; emptyPolicy: 'hide' | 'placeholder'; entries: readonly MenuItem[] // 0–200 authored
}
export type MenuItem =
  | { id: Uuid; kind: 'manual'; label: string; target: Target; children?: readonly MenuItem[] }
  | { id: Uuid; kind: 'group'; label: string; children: readonly MenuItem[] }
  | { id: Uuid; kind: 'dynamic'; selector: DiscoveryRule }
export type Target =
  | { kind: 'document'; documentId: Uuid }
  | { kind: 'route'; routeName: Token; parameters: Readonly<Record<Token, string>> }
  | { kind: 'external'; href: string }                                         // https:, mailto: or site-relative
export interface DiscoveryRule {
  projection: { key: Token; version: number }
  filter: Readonly<Record<Token, Json>>
  order: readonly { field: Token; direction: 'asc' | 'desc' }[]                // ends in a unique tie-break
  maxResults: number; depth: number                                            // 1–100 (default 20), 1–5
  exclude: readonly string[]                                                   // 0–100
  emptyPolicy: 'hide' | 'placeholder'
}

export interface ComponentRegistration {
  key: Token; version: number; labelKey: string; category: Token; descriptionKey: string
  properties: readonly { name: Token; type: ValueType; required: boolean; default?: Json; bindable: boolean
    accessibilityHintKey?: string; disclosure: 'public' | 'restricted' }[]      // 0–64
  slots: readonly { name: Token; min: number; max: number; accepts: readonly Token[]; role: Token }[] // 0–16, max ≤100
  renderer: { ref: Token; schemaVersions: readonly number[]; executionModes: readonly ('server' | 'client')[]
    fallback: 'omit' | 'placeholder'; dependencies: readonly Token[] }
  editor?: { ref: Token }
}
export interface ProjectionDescriptor {
  key: Token; version: number; titleKey: string; parameters: readonly Parameter[]
  fields: Readonly<Record<Token | 'date-time', FieldType>>
  scopes: readonly Token[]; disclosure: 'public' | 'restricted' | 'personal'
  cache: 'public-static' | 'none'; permission?: string; maxRecords: number     // ≤100
}
export interface ActionDescriptor {
  key: Token; version: number; labelKey: string; parameters: readonly Parameter[]
  permission?: string; confirmation: boolean; assurance?: Token
}
export interface Diagnostic {
  code: ErrorCode; severity: 'info' | 'warning' | 'error'; nodeId?: Uuid; itemId?: Uuid; field?: string
  messageKey: string; blocking: boolean; manualReview: boolean
}
```

### Structural rules

- Nodes form one tree per definition; node, item and binding IDs are unique within it and survive edits. Copies allocate new local IDs and remap internal references, never source IDs.
- References between pinned documents are bounded and acyclic. Menu depth is at most five; no repeated sibling target or duplicate current-page mark.
- A pinned reference resolves to exactly that version and locale, in scope and compatible. There is no implicit latest version. A withdrawn, erased or inaccessible version is never reached through an older pin (see gap G-02).
- Containment, slot cardinality, property types and required accessible fields follow the registration. A decorative image has empty alternative text; a meaningful one requires it.
- Base layout applies to compact; `medium` applies from 48rem and `wide` from 72rem of the container; missing values inherit from the next narrower rule.
- Built-in components: `section`, `container`, `grid`, `stack`, `heading`, `plain-text`, `rich-text`, `image`, `link`, `button`, `separator`, `list`, `card-collection`, `reusable-section`, `navigation`, `breadcrumb`. Starter patterns: blank, landing, article, directory, detail, header/footer, mixed navigation; none contains fictitious published data.
- A changed registry never rewrites stored definitions. Unsupported content is refused or quarantined; migration creates a reviewed new draft.

## 4. Operations

```ts
export interface Scope { installationId: string; tenantId: string | null; siteId: string | null
  ownerGroupId: string | null; visibility: 'installation-public' | 'scoped' }
export interface Context {
  scope: Scope                       // from the trusted host, never request data
  caller: unknown                    // result of resolveCaller, passed to decide untouched
  correlationId: Uuid; locale: Locale; themeRevision: string
  routeParameters?: Readonly<Record<Token, string>>; signal?: AbortSignal
}
export interface RevisionRef { kind: Kind; documentId: Uuid; version: number; locale: Locale; digest?: string }
export type Result<T> =
  | { status: 'success'; value: T; diagnostics: readonly Diagnostic[]; asOf?: string; coverage: 'complete' | 'partial' | 'unknown' }
  | { status: 'absent' }                                                       // missing and concealed are identical
  | { status: 'rejected' | 'unavailable' | 'cancelled' | 'timed-out'; error: PublicError; diagnostics: readonly Diagnostic[] }
  | { status: 'pending' | 'uncertain'; error?: PublicError; receipt?: string }
export interface PublicError { code: ErrorCode; messageKey: string; retry: 'no' | 'conditional'; correlationId?: Uuid }
```

No operation invents identity, authority, time or a commit. `rejected`, `cancelled` and `timed-out` mean no local side effect. A source mutation whose outcome cannot be established is `uncertain`; re-read before repeating it, never retry automatically.

| Operation (export) | Entry | Input → successful value | Permission |
|---|---|---|---|
| `composePageBuilder`, `describeRegistry`, `contributeTypes` | server | Options → composition, registry, Publisher types, readiness | Trusted composition |
| `validateDefinition` | core, server | Definition or `RevisionRef`, `'save' \| 'preview' \| 'publish'`, viewport, theme, locale → eligibility | `page-builder.author` when managed |
| `applyEdit` | core | Definition, edit → new Definition | Caller's own value |
| `compareDefinitions` | core | Base, current, local → changes, conflicts, merged when disjoint | Caller's own value |
| `instantiatePattern` | core | Pattern or `PinnedRef`, parameters, `'pin' \| 'copy'` → Definition | Caller's own value |
| `listDefinitions`, `getDefinition`, `listHistory`, `listBacklinks` | server | Filter/cursor or ID → Publisher projection (25 default, 100 maximum) | `author` + `view-draft` |
| `createDefinition`, `saveDefinition` | server | Kind, title, locale, Definition, address and summary, `expectedVersion` → Publisher receipt | `author` + `edit`; save also `view-draft` |
| `transitionDefinition` | server | `RevisionRef`, action, acknowledgements → Publisher receipt | `edit` or `publish` |
| `deleteDefinition` | server | `RevisionRef`, confirmations → Publisher result | `delete` |
| `getRegistry` | server | Kind, search, category, cursor → declarative metadata only | `author` |
| `listProjections`, `validateBinding` | server | Component/property, binding, samples → eligible descriptors, typed check | `author` |
| `validateExpression` | server | `TemplateExpression`, field type, sample or authorised value → typed sample | `author` |
| `previewDefinition` | server | `RevisionRef` or candidate, width 320–1920, `'sample' \| 'actual'` → `RenderResult` | `author` + `view-draft`/`edit`; `preview-data` for actual |
| `renderDefinition` | render | Eligible published revision or trusted static value, visitor context, placement → `RenderResult` | Public eligibility or reader grants |
| `resolveNavigation` | render | Menu revision, visitor context, breadcrumb context → `MenuResult` | Public eligibility or reader grants |
| `resolveTargets`, `inspectMenu` | server | Search/selector or candidate menu → eligible targets, bounded sample | `author` + `view-draft`/`edit` |
| `inspectImport`, `importDefinitions`, `exportPortable` | server | §4.3 | `import`/`export` + `edit`/`view-draft` |
| `queryQuality`, `contributeDiscovery` | server | Filter, cursor → derived findings, usage, public discovery fields | `quality` + `view-draft` |
| `dispatchInteraction` | render | Registered action, parameters → the source owner's result or uncertainty; never in preview | Visitor's source permission |
| `getSettings`, `changeSettings` | server | §9, through Configuration only | `settings` + Configuration grant |
| `getHealth` | server | Modes, ports, registry compatibility, limits; no confidential detail | `operate` |

### Signatures

`core` exports are synchronous and pure; all others are asynchronous and bounded by `Context.signal` and §7. `R<T>` is `Promise<Result<T>>`. `publisherTypes` and Publisher receipts are Publisher's own shapes, passed through unchanged.

```ts
export interface Command { requestId: Uuid }                                   // same ID only for the same intent
export interface Viewport { width: number; theme: Token; locale: Locale }      // width 320–1920
export interface Page<T> { items: readonly T[]; nextCursor?: string }
export interface Query { kind?: Kind; locale?: Locale; search?: string; category?: Token; state?: Token; cursor?: string; limit?: number }
export type Candidate = { definition: Definition } | { ref: RevisionRef }
export type PublisherReceipt = unknown
export interface RegistryView { components: readonly Omit<ComponentRegistration, 'renderer' | 'editor'>[] }
export interface Change { id: Uuid; op: 'added' | 'removed' | 'moved' | 'changed'; path?: string }
export interface Comparison { changes: readonly Change[]; conflicts: readonly Change[]; merged?: Definition }
export interface Eligibility { eligible: boolean; manualReview: boolean }
export type RenderSource = { ref: RevisionRef } | { trustedStatic: Definition }
export interface ImportMapping { components: Readonly<Record<string, string>>; references: Readonly<Record<string, string>>; assets: Readonly<Record<string, string>> }
export interface ImportPlan { digest: string; proposed: readonly { sourceId: string; title: string; kind: Kind }[] }
export interface ImportReceipt { items: readonly { sourceId: string; outcome: 'accepted' | 'rejected' | 'skipped' | 'uncertain'; ref?: RevisionRef; code?: ErrorCode }[] }
export interface QualityItem { ref: RevisionRef; diagnostics: readonly Diagnostic[]
  usage: readonly { key: Token; version: number; count: number }[] }
export type TransitionAction = 'submit' | 'withdraw' | 'publish' | 'unpublish' | 'archive' | 'reopen' | 'restore'

// …/core
export declare function validateDefinition(d: Definition, registry: RegistryView, mode: 'save' | 'preview' | 'publish', viewport?: Viewport): Result<Eligibility>
export declare function applyEdit(d: Definition, edit: Edit, registry: RegistryView): Result<Definition>
export declare function compareDefinitions(base: Definition, current: Definition, local: Definition): Result<Comparison>
export declare function instantiatePattern(source: Definition, parameters: Readonly<Record<Token, Json>>,
  use: { mode: 'copy' } | { mode: 'pin'; ref: PinnedRef }, registry: RegistryView): Result<Definition>

// …/render
export declare function renderDefinition(c: Context, source: RenderSource): R<RenderResult>
export declare function resolveNavigation(c: Context, source: RenderSource, breadcrumb?: readonly Target[]): R<MenuResult>
export declare function dispatchInteraction(c: Context, action: { key: Token; version: number },
  input: Command & { parameters: Readonly<Record<Token, Json>> }): R<unknown>   // source owner's result

// …/server
export declare function describeRegistry(): RegistryView
export declare function contributeTypes(): readonly unknown[]                  // Publisher document types
export declare function listDefinitions(c: Context, q: Query): R<PublisherReceipt>
export declare function getDefinition(c: Context, ref: RevisionRef): R<{ definition: Definition; ref: RevisionRef }>
export declare function listHistory(c: Context, ref: RevisionRef): R<PublisherReceipt>
export declare function listBacklinks(c: Context, ref: RevisionRef): R<PublisherReceipt>
export interface DocumentEnvelope { summary?: string | null; slug?: string; addressDate?: string | null } // slug: pages only
export declare function createDefinition(c: Context, i: Command & DocumentEnvelope & { title: string; locale: Locale; definition: Definition }): R<PublisherReceipt>
export declare function saveDefinition(c: Context, i: Command & DocumentEnvelope & { ref: RevisionRef; title: string; definition: Definition }): R<PublisherReceipt>
export declare function transitionDefinition(c: Context, i: Command & { ref: RevisionRef; action: TransitionAction
  publishAt?: string; unpublishAt?: string; acknowledgedLinks?: number; restoreVersion?: number }): R<PublisherReceipt>
export declare function deleteDefinition(c: Context, i: Command & { ref: RevisionRef }): R<PublisherReceipt>
export declare function getRegistry(c: Context, q: Query): R<RegistryView>
export declare function listProjections(c: Context, q: Query): R<Page<ProjectionDescriptor>>
export declare function validateBinding(c: Context, i: { node: CompositionNode; binding: Binding; sample?: Json }): R<Eligibility>
export declare function validateExpression(c: Context, i: { expression: TemplateExpression; field: FieldType; value?: Json }): R<{ sample?: Json }>
export declare function previewDefinition(c: Context, i: Candidate & { viewport: Viewport; data: 'sample' | 'actual' }): R<RenderResult>
export declare function resolveTargets(c: Context, i: { search?: string; selector?: DiscoveryRule; cursor?: string }): R<Page<NavigationItem>>
export declare function inspectMenu(c: Context, i: { menu: MenuDefinition; viewport: Viewport }): R<MenuResult>
export declare function inspectImport(c: Context, i: { manifest: PortableManifest; mapping?: ImportMapping }): R<ImportPlan>
export declare function importDefinitions(c: Context, i: Command & { manifest: PortableManifest; mapping: ImportMapping; digest: string }): R<ImportReceipt>
export declare function exportPortable(c: Context, i: { refs: readonly RevisionRef[] }): R<PortableManifest>
export declare function queryQuality(c: Context, q: Query & { refs?: readonly RevisionRef[] }): R<Page<QualityItem>>
export declare function contributeDiscovery(c: Context, ref: RevisionRef): R<{ title: string; description?: string
  headings: readonly string[]; links: readonly string[]; locale: Locale }>
export declare function getSettings(c: Context): R<{ revision: string; values: Readonly<Record<string, Json>> }>
export declare function changeSettings(c: Context, i: Command & { expectedRevision: string; values: Readonly<Record<string, Json>> }): R<{ revision: string }>
export declare function getHealth(c: Context): R<Readiness>
```

Publisher keeps no request-ID receipt, so after a lost acknowledgement the current version is re-read before any repeat.

Permissions in this table omit the `page-builder.` prefix; `view-draft`, `edit`, `publish` and `delete` mean `publisher.<type>.<action>`.

```ts
export type Edit =
  | { op: 'add'; parentId: Uuid; slot: Token; index: number; node: CompositionNode }
  | { op: 'move'; nodeId: Uuid; parentId: Uuid; slot: Token; index: number }
  | { op: 'remove' | 'duplicate'; nodeId: Uuid }
  | { op: 'set-props'; nodeId: Uuid; props: Readonly<Record<Token, Json>> }
  | { op: 'set-layout'; nodeId: Uuid; layout: Layout }
  | { op: 'set-bindings'; nodeId: Uuid; bindings: readonly Binding[] }
  | { op: 'set-menu'; menu: MenuDefinition }
export interface RenderResult {
  kind: 'rendered' | 'partial' | 'unavailable' | 'absent'
  tree?: SafeRenderNode; dependencies: readonly RevisionRef[]; cacheClass: 'public-static' | 'none'
}
export interface SafeRenderNode { key: string; component: { key: Token; version: number }
  props: Readonly<Record<Token, Json>>; slots: Readonly<Record<Token, readonly SafeRenderNode[]>>; layout: Layout
  accessible?: CompositionNode['accessible'] }
export interface MenuResult { kind: 'rendered' | 'partial' | 'unavailable' | 'absent'; label: string
  items: readonly NavigationItem[]; cacheClass: 'public-static' | 'none' }
export interface NavigationItem { key: string; label: string; href?: string; current: boolean; children: readonly NavigationItem[] }
```

`applyEdit` returns a new value and never mutates its input. Undo and redo are the editor holding up to 100 previous values in memory. Public results never carry authoring metadata, hidden names or counts.

### 4.1 Editing and saving

The editor saves explicitly, and automatically 2 seconds after input stops and at most 15 seconds after the last acknowledged save, with no overlapping saves; automatic save stops while the definition is invalid. Every save sends `expectedVersion`. On a version conflict or lost acknowledgement, re-read, compare base, current and local by stable ID, and offer discard, copy to a new draft, or apply disjoint changes. Unsaved work lives only in memory, is cleared on sign-out, revocation or scope change, and leaving with it prompts a warning.

### 4.2 Publisher binding

`contributeTypes` returns four Publisher document types for the host to pass to `composePublisher`: `page-builder-page` (addressed by `publisher.pageAddress`), `page-builder-template`, `page-builder-section`, `page-builder-menu` (`address: { kind: 'none' }`). Each has one field, `definition` (§3, with the structural and registry rules as schema refinements), is not listable in public listings and feeds, and declares no personal data. `lifecycle.approval` and `lifecycle.scheduling` take the `publisher` composition options; approval, publication and scheduling stay Publisher policy. Publisher cannot yet register `definition` (G-01).

Title, locale, summary, slug, address date and authors are Publisher's document envelope, never type fields. A Publisher save replaces the whole envelope, so `saveDefinition` reads the version named by `expectedVersion` and carries over `locale`, `authors` and every `DocumentEnvelope` value the caller leaves out. `createDefinition` sends an empty `authors` list and requires `slug` for a page; `slug` is refused for other kinds.

`listDefinitions` requires `Query.kind`. `state` maps to Publisher's status filter and `search` to its title search; results are newest-updated first, and `cursor` is an opaque form of Publisher's offset, at most 10,000. A `locale` filter is refused (G-07).

| Page Builder | Publisher |
|---|---|
| `createDefinition` | `createPublisherDocument`; `POST /api/publisher/admin/documents` |
| `saveDefinition`, `transitionDefinition` | `transitionPublisherDocument`; `POST …/admin/documents/{id}/actions` with `expectedVersion` |
| `deleteDefinition` | `deletePublisherDocument`; `DELETE …/admin/documents/{id}` |
| Lists, history, backlinks | `listPublisherDocuments`, `getPublisherDocument`, `listPublisherHistory`, `listPublisherBacklinks` |
| Public delivery | `resolvePublisherPath` (pages), `getPublishedDocument` (by document ID) |

`unpublish` and `archive` show backlinks first and send the count as `acknowledgedLinks`. Publisher redirects and hidden-equals-missing answers are honoured unchanged. Page Builder adds no document CRUD route. Rendering always revalidates, so an incompatible stored definition is never rendered by Page Builder.

### 4.3 Portable exchange

```ts
export interface PortableManifest {
  format: 'page-builder-definition'; schemaVersion: 1; kind: Kind
  definitions: readonly { sourceId: string; version: number; locale: Locale; title: string; definition: Definition }[] // ≤20
  requires: { components: readonly { key: Token; version: number }[]; projections: readonly { key: Token; version: number }[]
    profiles: readonly string[]; themeTokens: readonly Token[] }
  references: readonly { id: string; state: 'included' | 'unmapped' }[]
  provenance: { exportedAt: string; sourceInstallation?: string }
  digest: string
}
```

At most 5 MiB per batch. No executable asset, credential, private projection value, grant, approval or publication state; no media bytes. Unauthorised references become `unmapped` markers that reveal no identity or count. Inspection fetches nothing and changes nothing; it returns the digest, a mapping plan and diagnostics. Import requires the same digest and explicit mappings, revalidates, and creates new drafts only, with per-item `accepted`, `rejected`, `skipped` or `uncertain` receipts. Each document is atomic; the batch is not.

### 4.4 Rendering and visitor delivery

The host resolves installation, tenant, site, locale, route and visitor. Current exposure and reference eligibility are checked on every request before rendering or serving cached output. The author is never the visitor. Projections are batched per source, capped, and report `complete`, `partial`, `unavailable` or `absent`; unknown is never shown as empty, zero or available. A failed optional block is omitted or replaced by a safe placeholder; a failed required block makes the page unavailable. Server rendering produces semantic landmarks and headings; values are encoded by output context; no raw HTML is inserted.

Menus resolve current canonical addresses, evaluate discovery as the visitor, order deterministically with a key tie-break, remove inaccessible targets before display and hide empty groups. Breadcrumbs come from explicit route context. Navigation is never an access decision.

### 4.5 HTTP API

Present only in `authoring` mode with `page-builder.api-enabled`; otherwise every `/api/page-builder/*` request is a plain 404 before any port is called.

| Method and path | Operation |
|---|---|
| `GET /api/page-builder/registry` | `getRegistry` |
| `GET /api/page-builder/projections` | `listProjections` |
| `POST /api/page-builder/validate` | `validateDefinition` |
| `POST /api/page-builder/bindings/validate` | `validateBinding` |
| `POST /api/page-builder/expressions/validate` | `validateExpression` |
| `POST /api/page-builder/preview` | `previewDefinition` |
| `POST /api/page-builder/navigation/inspect` | `resolveTargets`, `inspectMenu` |
| `POST /api/page-builder/import/inspect`, `POST /api/page-builder/import`, `POST /api/page-builder/export` | Exchange |
| `POST /api/page-builder/quality/query` | `queryQuality` |

Bodies are strict UTF-8 JSON: the operation input without any caller, scope or authority field. Responses are the `Result` envelope. State-changing requests require a same-host `Origin`; admin, preview and export responses are `no-store`, `no-referrer`, not indexable and not frameable by third parties. Cursors are bound to scope and filter. Status: 200 success or per-item receipts; 201 all import creations known; 202 only for source-supplied durable acceptance; 400 invalid; 401; 403 (including step-up); 404 concealed; 409 stale or digest changed; 413; 429 with `Retry-After`; 503 unavailable; 504 deadline; 500 unexpected. There is no public render endpoint or arbitrary query endpoint; the host route delivers pages.

## 5. Template Engine binding

Provider: `TemplateEngine` `1.0.0-target`, capability compatibility 1, root package `@nuxt-layers/template-engine`. Its [contract](https://github.com/nuxt-layers/template-engine/blob/master/CONTRACT.md) governs the language; Page Builder has no parser, evaluator or formatter of its own. Visual-only composition does not require it.

### 5.1 Calls

Page Builder uses five of the six root exports; it never calls `expandTemplate`.

| Step | Call and input |
|---|---|
| Discovery and editor guidance | `describeProfile('liquid-restricted-v1')` |
| Parse | `parseTemplate({ version: 1, profile, mode: 'expression', text: expression.source, fragments: {} }, limits)` |
| Validate | `validateTemplate(parsed, { version: 1, fields: { value: <Field> }, result: <ValueType> }, { context: 'structured', locale, zone: 'UTC', limits })` |
| Evaluate | `evaluateExpression(validated, { version: 1, record: { value } })` |
| Errors | `templateErrorCatalogue()` with Error Normalisation |

Every call returns the engine's `Result<T>`; check `status` before use. The descriptor's `formattingRevision` must equal the stored `formattingRevision`, otherwise the definition is `incompatible-version` until reviewed and saved again. Handles are never stored, serialised or treated as authority; a process may reuse one only for identical source, schema, options and profile.

### 5.2 Names, types and data

An expression sees exactly one root binding, `value`: the binding's selected `field`, taken from the authorised projection. It sees no page, route, user or ambient data.

| Page Builder | Engine |
|---|---|
| Field token `unit-price` | Path name `unit_price` (replace `-` with `_`; injective for tokens) |
| Projection date record field `date-time` | Kept literally, as the engine's sole exception |
| Token whose engine name is reserved (keyword, filter name, `forloop`, `constructor`, `prototype`) | Registration refuses it on an expression-visible field |
| `string` with any `format` or `options` | `{ kind: 'string', maxLength? }`; format and options are checked afterwards |
| `number` with `integer` | `{ kind: 'number', min?, max? }`; integrality is checked afterwards |
| `boolean`, `list`, `record`, `nullable`, `optional` | Same meaning |

`expectedType` must equal the engine type derived from the target property. Page Builder then checks the returned value against the full property type: options, integrality, token, safe URL or reference, and for rich text `validateRichText` and `readRichText` on the returned source string. The result is a typed value, never markup or JSON to reparse.

- `escape` and `url_encode` yield context-tagged values that the engine does not allow in structured results. The editor does not offer them; the renderer encodes by context.
- `format_date` requires a closed record with `date`, `time` and/or `date-time` display strings, produced by the source owner with Clock. Page Builder never passes a clock sample, `Date` or callback.
- `locale` is always the effective page locale; `zone` is `UTC`. A locale outside the profile (initially `en-GB` only) refuses the expression with `invalid-locale`. There is no silent `en-GB` fallback. Non-expression content still renders.
- An absent optional field is omitted and declared optional; it is not converted to `null`, zero or empty. An unavailable or unknown source value is never evaluated.

### 5.3 Limits and failure

Page Builder passes lower limits, never higher ones: `sourceBytes` 4096, `schemaBytes` and `bindingBytes` 262144, `outputBytes` 16384, `iterations` 100; other engine ceilings apply unchanged. Expression mode has no loop construct, so the 1,000 iterations-per-render budget is satisfied without engine usage counters. Page Builder additionally enforces 16 KiB per result, 256 KiB of dynamic values per render, 50 ms per evaluation and 250 ms in total on a monotonic clock, 8 MiB evaluation memory through worker isolation where needed, and caller concurrency limits. Calls are synchronous and cannot be interrupted: an expired or cancelled result is discarded. Authority is rechecked before disclosure; successful evaluation grants nothing.

| Engine code (`template-engine.`) | Page Builder code (`page-builder.`) |
|---|---|
| `invalid-syntax`, `unsupported-feature`, `unknown-filter`, `invalid-filter-arguments`, `filter-domain`, `type-mismatch`, `unknown-fragment`, `fragment-cycle`, `unsafe-context`, `invalid-input` | `invalid-expression` |
| `invalid-binding`, `missing-binding`, `unknown-binding`, `unsafe-value` | `invalid-binding` |
| `invalid-schema` | `projection-incompatible` |
| `unsupported-version`, `incompatible-handle` | `incompatible-version` |
| `unsupported-locale` | `invalid-locale` |
| `limit-exceeded` | `limit-exceeded` |
| `invalid-options`, `internal` | `internal` |

The engine code is kept as the source error. Its source locations (UTF-16 offsets) are shown only to authorised authors of that expression; source text and values never appear in errors or logs. A missing or incompatible engine is `dependency-unavailable`. Any failure makes the affected block follow its required or `missingPolicy` rule; no alternative interpreter is ever used.

## 6. Errors

Catalogue source `page-builder`, Error Normalisation schema 1, revision `1`. `inputCode`, `code` and `messageKey` are the same token, `page-builder.<suffix>`.

```ts
export type ErrorSuffix =
  | 'invalid-definition' | 'invalid-field' | 'invalid-layout' | 'invalid-slot'
  | 'invalid-locale' | 'invalid-reference' | 'unsafe-url' | 'invalid-import'
  | 'invalid-binding' | 'invalid-expression' | 'limit-exceeded' | 'throttled'
  | 'unknown-component' | 'incompatible-version' | 'theme-incompatible' | 'projection-incompatible'
  | 'reference-cycle' | 'duplicate-target' | 'broken-reference' | 'quality-blocked'
  | 'revision-conflict' | 'digest-changed' | 'transition-refused' | 'outcome-uncertain'
  | 'unauthenticated' | 'forbidden' | 'assurance-required' | 'scope-invalid'
  | 'not-found' | 'dependency-unavailable' | 'source-unavailable' | 'required-evidence-unavailable'
  | 'render-unavailable' | 'timed-out' | 'cancelled' | 'internal'
  | 'unknown'
export type ErrorCode = `page-builder.${ErrorSuffix}`
export declare const errorCatalogue: import('@nuxt-layers/error-normalisation').Catalogue
```

| Suffixes (`ErrorSuffix`) | Category | Retry | Severity |
|---|---|---|---|
| `invalid-definition`, `invalid-field`, `invalid-layout`, `invalid-slot`, `invalid-locale`, `invalid-reference`, `unsafe-url`, `invalid-import`, `invalid-binding`, `invalid-expression`, `limit-exceeded` | invalid | conditional | warning |
| `throttled` | throttled | conditional | warning |
| `unknown-component`, `incompatible-version`, `theme-incompatible`, `projection-incompatible`, `reference-cycle`, `duplicate-target`, `broken-reference`, `quality-blocked`, `revision-conflict`, `digest-changed`, `transition-refused`, `outcome-uncertain` | conflict | conditional | warning |
| `unauthenticated` | unauthenticated | conditional | info |
| `forbidden`, `assurance-required`, `scope-invalid` | forbidden | conditional | warning |
| `not-found` | not_found | no | info |
| `dependency-unavailable`, `source-unavailable`, `required-evidence-unavailable`, `render-unavailable`, `timed-out`, `cancelled` | unavailable | conditional | error |
| `internal` | internal | conditional | error |
| `unknown` | unclassified | conditional | error |

`conditional` means only after correction, restored authority or dependency recovery. Publisher failures remain Publisher's: `version-stale` maps to `revision-conflict`, `insufficient-assurance` to `assurance-required`, `not-found` and `forbidden` to the same names, other `conflict` reasons to `transition-refused`, `validation-failed` to `invalid-definition`, `unavailable` to `source-unavailable`. No raw upstream error, stack or protected identifier is returned.

## 7. Limits, cache and lifecycle

Configuration may lower these; nothing raises them. Oversize input is refused before processing.

| Resource | Maximum |
|---|---|
| Definition (UTF-8, excluding assets) | 1 MiB; 500 authored nodes; depth 12; 200 bindings |
| Expansion | 2,000 nodes; reference depth 5; 50 referenced revisions |
| Source reads per render | 20 projection requests; 100 records each, 500 total; 500 ms each, 2 s total |
| Output | 2 MiB serialised; 200 menu entries, depth 5 |
| Requests | Validation 2 s; import inspection 5 s; import 5 MiB, 20 definitions |
| Concurrency | 8 renders per caller, 32 per tenant per worker, 100 per worker; 2 imports per tenant |
| Rate (default) | 60 edit or preview, 120 public requests per minute per principal or abuse-control identity |

Targets on a representative 100-node definition: editor feedback p95 ≤100 ms; first usable editor ≤2 s excluding remote loading; validation p95 ≤250 ms; render and menu p95 ≤300 ms excluding source waits; public Core Web Vitals p75 LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1 on measured mobile and desktop pages.

Optional caching holds only public static output confirmed eligible by the source, keyed by revision, theme revision, registry, schema, profile, locale, scope, route-parameter digest and source revisions; TTL at most 60 s and never beyond source expiry; at most 64 MiB per instance. Exposure is rechecked before reuse. Preview, personalised, consent-dependent and failed-authority results are never cached; there is no stale-on-error.

Instances are stateless. Readiness reports each mode and port and is false for features with a missing or incompatible provider. Shutdown stops intake, cancels cancellable work and drains within 5 s. Cancellation never claims to reverse a submitted Publisher commit. Source change events are only invalidation hints: duplicated, delayed or reordered hints invalidate conservatively and are reconciled by re-reading. Page Builder emits no domain events and schedules no work.

## 8. Host ports and dependencies

Page Builder ships the adapters from these ports to published providers; the host binds each once. A test substitute may implement them; production never substitutes a mock.

```ts
export interface PageBuilderPorts {
  resolveCaller(event: unknown): Promise<unknown | null>
  resolveScope(event: unknown): Promise<Scope | null>
  decide(caller: unknown, action: string, resource: { siteId: string | null; type: string; documentId: string | null }):
    Promise<{ allowed: boolean; reason?: string }>                             // reason 'step-up' → assurance-required
  projections?: (request: { key: Token; version: number; selector: Readonly<Record<Token, Json>>; fields: readonly string[];
    limit: number }, context: Context) => Promise<{ status: 'complete' | 'partial' | 'unavailable' | 'absent';
    records: readonly Json[]; revision?: string; asOf?: string; cache: 'public-static' | 'none'; validUntil?: string }>
  assets?: { resolve(input: { siteId: string; assetIds: readonly string[] }):
    Promise<Readonly<Record<string, { url: string; width?: number; height?: number } | null>>> }
  clock?: { now(): string }
  settings?: { read(scope: Scope): Promise<{ revision: string; values: Readonly<Record<string, Json>> } | 'unavailable'>
    change(context: Context, expectedRevision: string, values: Readonly<Record<string, Json>>): Promise<Result<{ revision: string }>> }
  evidence?: { record(event: SafeEvent): Promise<'custody-confirmed' | 'refused' | 'unknown'> }
  diagnostics?: { record(event: SafeEvent): Promise<void> }
  signals?: { record(event: SafeEvent): void }
  cache?: { get(key: string): Promise<Json | undefined>; set(key: string, value: Json, ttlSeconds: number): Promise<void>
    invalidate(tags: readonly string[]): Promise<void> }
}
export interface SafeEvent { code: string; severity: 'info' | 'warning' | 'error'; operation: string; outcome: string
  scope?: Scope; correlationId: Uuid; occurredAt?: string; durationMs?: number
  resource?: { type: string; id: string; version?: number } }
```

| Provider | Use | When absent or failing |
|---|---|---|
| Error Normalisation | Catalogue and projection (required, all modes) | Composition refused |
| Publisher | §4.2 | Managed authoring and published delivery disabled |
| Template Engine | §5 | Expression-enabled operations refused |
| UUID Generator | §10 | New identifiers and affected validation refused |
| Theme Manager | `useThemeRuntime()`, `parseThemeDefinition`, semantic class vocabulary | Presentation disabled; no alternative theme |
| UI | Published components (`UiButton`, `UiInput`, `UiSelectMenu`, `UiTable`, `UiWorkspace`, `UiAlert`, …) | Presentation disabled |
| Rich Text | `createRichTextFieldValidator`, `validateRichText`, `readRichText`, `validateRichTextDestination` | Formatted blocks refused |
| Content Editor | Formatted-field controls | Formatted-field authoring disabled (G-04) |
| Authorisation, Authentication, Identity | `decide` and trusted caller through the host; permissions registered in Authorisation's catalogue | Protected operations denied |
| Configuration | §9 | Managed mode disabled unless settings are explicitly fixed at composition |
| Clock | `now()`; source owners format display values | Time-dependent exposure refused; no invented time |
| Media | `assets.resolve`, matching Media's Publisher asset adapter | Media selection disabled; safe placeholder |
| Privacy, Legal Compliance | Constraints, mediated by source owners | Affected disclosure refused where required |
| Metadata, Search | Optional discovery through registered projections | Manual and Publisher menus still work (G-05) |
| Audit | Mandatory evidence where policy requires | Affected action or disclosure refused |
| Logging, Observability | Safe events | Coverage gap recorded; no recursion or rollback |
| Caching | Optional | Render uncached with current authority |
| Reporting, Help, Localisation | Optional contributions | Individual views and inline guidance remain |
| Content Security, SEO, Site Hosting, Workflow, Scheduler, Message Queue, Storage | Indirect, through their owners or the host | No direct interface, worker or store |

## 9. Permissions, settings and data protection

| Permission | Allows |
|---|---|
| `page-builder.author` | Editor, registry, validation, menu and binding authoring; no publication right |
| `page-builder.preview-data` | Actual data in protected preview, subject to each source |
| `page-builder.import`, `page-builder.export` | Inspect and commit imports; export authorised revisions |
| `page-builder.quality` | Derived quality and report inputs |
| `page-builder.settings` | View and propose operational settings |
| `page-builder.operate` | Detailed readiness and diagnostics; no business-data privilege |

Publisher's four per-type permissions apply independently and are never replaced. High-risk export, actual-data preview where policy requires, privileged configuration, destructive acts and cross-scope sharing require recent step-up, checked at execution.

| Setting (`page-builder.`) | Default and bound | Scope |
|---|---|---|
| `api-enabled` | `true` | Installation |
| `autosave-enabled` | `true`; a session may turn it off | Tenant, site |
| `max-nodes`, `max-depth` | 500 (1–500), 12 (1–12) | Effective |
| `max-menu-results` | 100 (1–100) per selector | Effective |
| `max-projection-requests` | 20 (0–20) | Effective |
| `render-deadline-ms` | 2000 (250–2000) | Effective |
| `public-cache-ttl-seconds` | 60 (0–60) | Effective |
| `allowed-component-keys`, `allowed-source-keys` | Subset of installed registrations | Effective |
| `enabled-locales` | Subset of site locales, at least one | Effective |
| `allow-actual-data-preview` | `false` | Site |
| `import-enabled`, `export-enabled` | `true`; a restrictive policy wins | Tenant, site |

Installation clamps tenant and site; site inherits tenant, then installation, then default. An invalid or unavailable required value refuses the mode. There are no secrets.

Authorise every operation for the current installation, tenant, site, group and resource; no inherited or implied cross-tenant right. Public is a disclosure policy, not a scope bypass. A scope switch or sign-out clears working state, previews, cursors and cache. Treat definitions, imports, parameters, URLs, source responses and expression output as untrusted. Never put personal data or secrets in definitions, URLs, message keys or events. Page Builder sets no cookie, profiles no visitor and retains nothing; Publisher owns retention, holds and erasure.

**Diagnostic codes** (prefix `page-builder.`): `registry-rejected`, `dependency-unavailable`, `render-failed`, `render-partial`, `expression-limit`, `binding-failed`, `compatibility-failed`, `import-rejected`, `scope-denied`, `evidence-unavailable`, `outcome-unknown`, `hydration-failed`, `readiness-changed`.

**Evidence codes** (prefix `page-builder.`): `registry-activation`, `security-configuration-changed`, `protected-preview-accessed`, `portable-exported`, `portable-import-requested`, `privileged-action-denied`, `unsafe-content-rejected`, `required-control-refused`. Protected preview, export and privileged configuration require confirmed custody first where policy says so. The source owner records its own commits.

Signals: operation outcome counts and durations, cache hits, throttling, source timeouts, in-flight load and registry compatibility; never visitor identity.

## 10. UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a conditional dependency for authoring, copy, import and node identity validation. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding.
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse authoring, copy, import or validation requiring the binding; rendering already-valid definitions remains independent. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## 11. Open provider gaps

These are limits of current provider contracts, not changes to the approved design. None authorises a workaround.

| ID | Gap | Effect until closed |
|---|---|---|
| G-01 | Publisher refuses record maps in type fields, which `definition` needs (`props`, `slots`, selectors, parameters), and its publish and scheduled publish do not run the type's schema. A Publisher change is proposed, not accepted | The four types cannot be registered, so saved authoring, publication and published delivery are unavailable. `core` and `trustedStatic` rendering are unaffected. Publication stays disabled until both are closed |
| G-02 | Publisher publishes no public read of a specific non-current version | A pin renders only while it equals the current published version; otherwise `broken-reference` |
| G-03 | Publisher stores one `locale` per document and states no grouping of locale variants; an owner group applies to a whole site, not to one document | No linked locale variants; no per-document group ownership or group-owned sharing |
| G-04 | Content Editor has no public contract; UI publishes no rich-text view | Formatted-field authoring disabled; formatted blocks render only when the host supplies a registered safe-tree view |
| G-05 | Metadata, Site Hosting and Content Security publish only partial facets; SEO publishes none consumed here | Taxonomy discovery, Site Hosting binding and SEO projection are unavailable; the host supplies trusted scope and safety is enforced through Publisher and Media |
| G-06 | Theme Manager reports no supported server composition for stored themes and no server theme revision | Only the public stylesheet and client runtime are used; the host supplies `themeRevision`, and without it output is not cached |
| G-07 | Publisher's administration list filters by type, status and title only, in one order, by offset | No locale filter or alternative order in definition lists |

## 12. Presentation, help and internationalisation

Screens mount under `/page-builder` (remountable), with one navigation entry and dashboard card when authorised. Public pages use host routes and `…/render`.

| Route | Screen |
|---|---|
| `/` | Shortcuts, qualified counts, recent drafts |
| `/pages`, `/templates`, `/sections`, `/navigation` | Lists, create, copy, pin |
| `/pages/{id}`, `/{kind}/{id}` | Visual editor: outline and palette, responsive canvas, Content, Layout, Style, Data and Accessibility tabs |
| `/{kind}/{id}/preview` | Saved or unsaved, viewport, locale, theme, sample or actual; labelled unpublished; never shareable |
| `/navigation/{id}` | Ordered tree editor, targets, discovery rules, coverage findings |
| `/{kind}/{id}/history` | Revisions, comparison and permitted Publisher actions |
| `/components`, `/quality`, `/exchange`, `/settings`, `/status` | Registry, findings, transfer, settings, operator status |

Embeddable components: `PageBuilderEditor`, `PageBuilderPreview`, `PageBuilderMenuEditor`, `PageBuilderRenderer`, `PageBuilderNavigation`, `PageBuilderBreadcrumb`.

Requirements: WCAG 2.2 AA and ATAG 2.0 AA (both parts), assessed separately; Theme Manager vocabulary only in light, dark and high contrast; reflow from 320 to 1920 px; three panes from 72rem, one side pane from 48rem, sequential views below; every drag action has keyboard and button equivalents; touch targets ≥44 px; RTL and reduced motion; announced status without stealing focus; loading, empty, error, conflict, pending and uncertain states are distinct; destructive actions confirm impact. The editor prompts for alternative text, headings, meaningful links and contrast.

Help: `help/manifest.json` namespace `page-builder`, en-GB, topics `start`, `pages`, `templates`, `sections`, `editor`, `layout`, `components`, `accessibility`, `bindings`, `expressions`, `preview`, `navigation`, `save-conflict`, `publication`, `restore-delete`, `exchange`, `quality`, `settings`, `status`, `errors`, restricted to their audiences. Essential guidance stays inline when Help is absent.

Messages: `i18n/` namespace `page-builder`, complete en-GB, key families `navigation.*`, `screen.*`, `editor.*`, `menu.*`, `preview.*`, `action.*`, `status.*`, `exchange.*`, `quality.*`, `setting.*` and one key per §6 code. No hard-coded interface text, raw HTML or protected values as parameters. Content and menu labels are Publisher document locale content, not interface messages.

## 13. Test substitutes

A substitute implements the same exports, closed models, result statuses, error codes and limits, holds values only in memory, and is refused in production. It reproduces concealed-absent, version conflict, lost acknowledgement (`uncertain`), provider unavailable, denied and expired-deadline cases, and never grants permission by default. A fixture stub covers only the inputs it declares. Fixture results are not operational evidence.

## 14. Contract reconciliation

| Contract | Basis checked | Result |
|---|---|---|
| Template Engine `1.0.0-target` | Exports, models, names, contexts, filters, limits, locale, errors | Reconciled in §5. No engine change required |
| Publisher | Types, envelope, operations, routes, permissions, concurrency, errors, against its code | Reconciled in §4.2; gaps G-01 to G-03 and G-07 |
| UUID Generator `1.0.0-target` | §10 | Reconciled |
| Error Normalisation `1.0.0-target` | Catalogue schema 1, category, retry, severity | Reconciled |
| Rich Text 1 | Field validator, save check, safe read | Reconciled; view gap G-04 |
| Theme Manager, UI | Published surfaces and vocabulary | Reconciled with G-04 and G-06 |
| Media | Publisher asset adapter shape | Reconciled; it records use for `publisher` and reserves none |
| Clock | Source-side `format` and `now()` | Reconciled |
| Authorisation | `decide(caller, action, resource)` | Reconciled |
| Configuration, Audit, Logging, Observability, Caching, Search, Reporting, Help, Localisation, Privacy, Legal Compliance | Ownership boundary only; Page Builder ports in §8 | Operation-level adapter conformance is **not yet verified**; it is implementation work |

## 15. Acceptance and compatibility

| ID | Required evidence (none yet produced) | Requirements |
|---|---|---|
| PB-C01 | Independent consumer uses root contract alone, one composition call, ≤50 lines; renderer bundle excludes editor | PB-01, 09, 12, 27, 28 |
| PB-C02 | Models, registry, slots, layout, limits, cycles, versions, positive and negative | PB-02, 03, 04, 11 |
| PB-C03 | Authoring against real Publisher: conflicts, lost acknowledgement, direct-API bypass, approval invalidation | PB-07, 14, 23 |
| PB-C04 | Bindings and every §5 mapping, including reserved names, locale refusal, limits, unavailable engine, visual-only mode | PB-06, 13, 25 |
| PB-C05 | Manual, automatic and hybrid menus; hidden targets and counts never leak | PB-29–37 |
| PB-C06 | Access isolation, revocation, injection, unsafe URL, protected preview | PB-08 |
| PB-C07 | Failures, errors, diagnostics, evidence, reporting, exchange | PB-15–21 |
| PB-C08 | Every screen, state, help topic and message; WCAG and ATAG; owner visual approval | PB-22–26, STD-PB-01–07 |
| PB-C09 | Measured capacity and Core Web Vitals | PB-08 |
| PB-C10 | Integrated host with accepted providers | PB-05, 10 and G4 |

Compatible releases preserve accepted schema, operations, error meanings and bounds. A breaking change needs a new contract or schema version, explicit selection and reviewed migration into new drafts. This document authorises no implementation, release or claim of conformance.

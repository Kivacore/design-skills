---
name: kiva-ui-react-components
description: Catalog of every @kivacore/ui React (web) component and hook — descriptions, import paths, and per-component llms.txt documentation links. Use when picking a Kiva UI component for a feature, discovering what @kivacore/ui ships, installing a component via the CLI, or before wiring any DataGrid / form / calendar / kanban / editor / panel / picker component so you can fetch its exact API from the docs. Triggers on "which Kiva component", "is there a @kivacore/ui component for…", "add a Kiva UI component", "list Kiva components", or any @kivacore/ui component/hook lookup.
---

# Kiva UI — React Components

`@kivacore/ui` is the Kiva web component library (React 19 + Tailwind v4, distributed via a self-hosted shadcn registry). This skill is the **master index**: every web component and hook, with a one-line description, its import path, and a link to its `llms.txt` documentation page.

## How to use this skill

1. **Find the component** in the categorized tables below (or the [hooks catalog](references/hooks-catalog.md)).
2. **Fetch its `llms.txt` page** (the link in each row) with `WebFetch` (or `curl`) **before writing code**. The catalog descriptions are intentionally short; the `llms.txt` page is the source of truth for props, types, variants, sizes, usage snippets, and dependencies. Never guess a component's API — read the page.
3. **Install** it into a consuming project with the Kiva UI CLI:
   - Component: `kiva-ui add @kivacore/ui-<slug>` (e.g. `kiva-ui add @kivacore/ui-data-grid`)
   - Hook: `kiva-ui add @kivacore/hooks-<slug>` (e.g. `kiva-ui add @kivacore/hooks-use-kiva-data-grid`)
4. **Import** from the package export:
   - Component: `import { DataGrid } from '@kivacore/ui/components/data-grid';`
   - Hook: `import { useKivaDataGrid } from '@kivacore/ui/library/hooks/use-kiva-data-grid';`
   - Primitive: `import { Button } from '@kivacore/ui/primitives/ui/button';`

> Docs base URL is `https://ui.kivacore.com`. The per-page LLM doc lives at `…/docs/web/<section>/<slug>/llms.txt`; the human page drops the `/llms.txt` suffix.

## Master documentation indexes

Fetch these when you need the full library at once instead of a single component:

- **All web components & hooks (index):** https://ui.kivacore.com/llms-web.txt
- **All web components & hooks (full text, concatenated):** https://ui.kivacore.com/llms-full-web.txt
- **Everything (web + native, index):** https://ui.kivacore.com/llms.txt
- **Everything (web + native, full text):** https://ui.kivacore.com/llms-full.txt

## Connection model

- **Standalone components** work with local props/state — no backend needed.
- **Kiva-connected components** (the "Kiva" section + most `useKiva*` hooks) need an authenticated `@kivacore/api-client`. The pattern is: pick the presentational component, then wire it with its `useKiva*` hook, which fetches data and returns ready-to-spread props.
- For tenant-aware date/number formatting across grids, calendars, filters, and value renderers, mount `<KivaTenantProvider client={...} enabled={authReady} userTimezone={tz}>` once near the app root (see `useKivaTenant`).

## When to also load another skill

- Full **data-grid / record-list pages** (saved views, toolbar, filtering, paging) → `kiva-data-grid-page-design`.
- **Record forms / detail / inline-edit** UIs → `kiva-record-detail-form-design`.
- **CRM-style two-pane detail pages** → `kiva-crm-like-detail-page-design`.
- **Query payloads / API calls** (filters, aggregations, child queries) → `kiva-api-dev`.

---

# Component catalog (web)

Each row links to the component's `llms.txt` — read it before implementing.

### Data grids, tables, galleries & pivots

| Component | Import | Description |
|-----------|--------|-------------|
| [Data Grid](https://ui.kivacore.com/docs/web/components/data-grid/llms.txt) | `@kivacore/ui/components/data-grid` | A virtualized, editable spreadsheet-like data grid with sorting, filtering, grouping, cell selection, and keyboard navigation. |
| [Data Grid View Select](https://ui.kivacore.com/docs/web/components/data-grid-view-select/llms.txt) | `@kivacore/ui/components/data-grid-view-select` | A view selector with integrated view editor for DataGrid. Supports dropdown, horizontal-tabs, and vertical-tabs variants with full CRUD operations on saved views. |
| [Data Table](https://ui.kivacore.com/docs/web/components/data-table/llms.txt) | `@kivacore/ui/components/data-table` | A lightweight, read-only TanStack table for Kiva data sources with value renderers, row selection, grouping, and optional pagination. |
| [Data Gallery](https://ui.kivacore.com/docs/web/components/data-gallery/llms.txt) | `@kivacore/ui/components/data-gallery` | A standalone, virtualized card gallery view for record lists. Toolbar-driven card design (variant, cover style, density, field bindings) plus full TanStack Table integration for sorting, filtering, grouping, and saved views. |
| [Data Table Filter](https://ui.kivacore.com/docs/web/components/data-table-filter/llms.txt) | `@kivacore/ui/components/data-table-filter` | A composable filter bar for data tables with text, number, date, option, and multi-option column types. |
| [Data Table Side Filters](https://ui.kivacore.com/docs/web/components/data-table-side-filters/llms.txt) | `@kivacore/ui/components/data-table-side-filters` | An always-visible side filter panel for e-commerce-style listings — covers every Kiva field type and emits the same RuleGroupType JSON as the Query Builder. |
| [Tree Table](https://ui.kivacore.com/docs/web/components/tree-table/llms.txt) | `@kivacore/ui/components/tree-table` | Tree Table component with multiple variants and sizes. |
| [Tree View](https://ui.kivacore.com/docs/web/components/tree-view/llms.txt) | `@kivacore/ui/components/tree-view` | Tree View component with multiple variants and sizes. |
| [Pivot Grid](https://ui.kivacore.com/docs/web/components/pivot-grid/llms.txt) | `@kivacore/ui/components/pivot-grid` | A standalone pivot grid with 3-level row and column hierarchies, subtotals, grand totals, drilldown, pinning, resizing, and export. |
| [Pivot Calendar](https://ui.kivacore.com/docs/web/components/pivot-calendar/llms.txt) | `@kivacore/ui/components/pivot-calendar` | Calendar component that pivots time-based statistics across four layouts — full month, days of a week, days of a month, or months of a year — with grouping, tooltips, and local or remote aggregation. |
| [PivotFilter](https://ui.kivacore.com/docs/web/components/pivot-filter/llms.txt) | `@kivacore/ui/components/pivot-filter` | Horizontal or vertical strip of count-tagged pills used to quickly slice a list by one dimension — status, user, date bucket, or any other categorical value. |

### Records, forms, schemas & values

| Component | Import | Description |
|-----------|--------|-------------|
| [Form Fields](https://ui.kivacore.com/docs/web/components/form-fields/llms.txt) | `@kivacore/ui/components/form-fields` | Dynamic form field system powered by TanStack Form. 49 field types with automatic dispatch via DynamicFormField. |
| [Value Renderers](https://ui.kivacore.com/docs/web/components/value-renderers/llms.txt) | `@kivacore/ui/components/value-renderers` | Read-only value display system for table cells, detail views, and kanban cards. 44 renderer types with automatic dispatch via DynamicValue. |
| [Form Builder](https://ui.kivacore.com/docs/web/components/form-builder/llms.txt) | `@kivacore/ui/components/form-builder` | A drag-and-drop form designer with a field palette, canvas, properties panel, live preview and code export for TanStack Form, React Hook Form, Zod and raw useState. |
| [Json Schema Form](https://ui.kivacore.com/docs/web/components/json-schema-form/llms.txt) | `@kivacore/ui/components/json-schema-form` | Json Schema Form component with multiple variants and sizes. |
| [Json Schema Designer](https://ui.kivacore.com/docs/web/components/json-schema-designer/llms.txt) | `@kivacore/ui/components/json-schema-designer` | A row-based JSON Schema designer ported from extend-hq's schema-builder. Edit property name, type, description and enum values inline; add children directly from each container; preview the live JSON Schema in the side tab. |
| [Editable Record Detail](https://ui.kivacore.com/docs/web/components/editable-record-detail/llms.txt) | `@kivacore/ui/components/editable-record-detail` | Inline record editing with change tracking, validation, hidden fields, and a floating action bar. |
| [Editable Value](https://ui.kivacore.com/docs/web/components/editable-value/llms.txt) | `@kivacore/ui/components/editable-value` | Inline editable field with display/edit mode switching, popover auto-open, and change tracking. |
| [Schema Repeater](https://ui.kivacore.com/docs/web/components/schema-repeater/llms.txt) | `@kivacore/ui/components/schema-repeater` | Schema Repeater component with multiple variants and sizes. |
| [Query Builder](https://ui.kivacore.com/docs/web/components/query-builder/llms.txt) | `@kivacore/ui/components/query-builder` | Query Builder component. |

### Scheduling, time & boards

| Component | Import | Description |
|-----------|--------|-------------|
| [Calendar](https://ui.kivacore.com/docs/web/components/calendar/llms.txt) | `@kivacore/ui/components/calendar` | Calendar component. |
| [Kanban](https://ui.kivacore.com/docs/web/components/kanban/llms.txt) | `@kivacore/ui/components/kanban` | A drag-and-drop kanban board with sortable columns and items, column reordering, overlay previews, and final drop zones for archiving or completing tasks. |
| [Gantt](https://ui.kivacore.com/docs/web/components/gantt/llms.txt) | `@kivacore/ui/components/gantt` | A Gantt chart component with drag-and-drop task scheduling, timeline zoom, custom markers, and sidebar navigation. |
| [Timeline](https://ui.kivacore.com/docs/web/components/timeline/llms.txt) | `@kivacore/ui/components/timeline` | Vertical timeline with status indicators, alternate layout, animated entrance, and custom content slots. |
| [Resource Scheduler Panel](https://ui.kivacore.com/docs/web/components/resource-scheduler-panel/llms.txt) | `@kivacore/ui/components/resource-scheduler-panel` | Resource Scheduler Panel component. |
| [Time Slot Scheduler](https://ui.kivacore.com/docs/web/components/time-slot-scheduler/llms.txt) | `@kivacore/ui/components/time-slot-scheduler` | Time Slot Scheduler component. |
| [Date Time Picker](https://ui.kivacore.com/docs/web/components/date-time-picker/llms.txt) | `@kivacore/ui/components/date-time-picker` | Date Time Picker component with multiple variants and sizes. |
| [Date Time Range Picker](https://ui.kivacore.com/docs/web/components/date-time-range-picker/llms.txt) | `@kivacore/ui/components/date-time-range-picker` | Date Time Range Picker component with multiple variants and sizes. |
| [Day Picker](https://ui.kivacore.com/docs/web/components/day-picker/llms.txt) | `@kivacore/ui/components/day-picker` | Day Picker component with multiple variants and sizes. |
| [Duration Select](https://ui.kivacore.com/docs/web/components/duration-select/llms.txt) | `@kivacore/ui/components/duration-select` | Duration Select component with multiple variants and sizes. |

### Inputs, pickers & buttons

| Component | Import | Description |
|-----------|--------|-------------|
| [Avatar Select](https://ui.kivacore.com/docs/web/components/avatar-select/llms.txt) | `@kivacore/ui/components/avatar-select` | Avatar Select component with multiple variants and sizes. |
| [Avatar Thumbnail](https://ui.kivacore.com/docs/web/components/avatar-thumbnail/llms.txt) | `@kivacore/ui/components/avatar-thumbnail` | Avatar Thumbnail component with multiple variants and sizes. |
| [Radio Group](https://ui.kivacore.com/docs/web/components/radio-group/llms.txt) | `@kivacore/ui/components/radio-group` | Radio Group component with multiple variants and sizes. |
| [Mega Select](https://ui.kivacore.com/docs/web/components/mega-select/llms.txt) | `@kivacore/ui/components/mega-select` | Mega Select component. |
| [Tree Select](https://ui.kivacore.com/docs/web/components/tree-select/llms.txt) | `@kivacore/ui/components/tree-select` | A select dropdown backed by a tree. Single mode renders like Select; multi mode renders like Tag Select. Hierarchical search, expand-all and parent-cascade checking come from the embedded Tree View. |
| [Search Input](https://ui.kivacore.com/docs/web/components/search-input/llms.txt) | `@kivacore/ui/components/search-input` | Search Input component with multiple variants and sizes. |
| [Kiva Data Source Picker](https://ui.kivacore.com/docs/web/components/kiva-data-source-picker/llms.txt) | `@kivacore/ui/components/kiva-data-source-picker` | Kiva Data Source Picker component with multiple variants and sizes. |
| [Place Autocomplete](https://ui.kivacore.com/docs/web/components/place-autocomplete/llms.txt) | `@kivacore/ui/components/place-autocomplete` | Place Autocomplete component with multiple variants and sizes. |
| [Kiva Icon](https://ui.kivacore.com/docs/web/components/kiva-icon/llms.txt) | `@kivacore/ui/components/kiva-icon` | Kiva Icon component with multiple variants and sizes. |
| [Morph Popover](https://ui.kivacore.com/docs/web/components/morph-popover/llms.txt) | `@kivacore/ui/components/morph-popover` | Morph Popover component with multiple variants and sizes. |
| [Confirmation Button](https://ui.kivacore.com/docs/web/components/confirmation-button/llms.txt) | `@kivacore/ui/components/confirmation-button` | Confirmation Button component with multiple variants and sizes. |
| [Contact Channels Field](https://ui.kivacore.com/docs/web/components/contact-channels-field/llms.txt) | `@kivacore/ui/components/contact-channels-field` | A backend-agnostic, fully controlled editor for a record's contact channels, their consent cache and validation status. |
| [Stepper](https://ui.kivacore.com/docs/web/components/stepper/llms.txt) | `@kivacore/ui/components/stepper` | A multi-step progress indicator with 6 visual variants, horizontal/vertical orientation, animated transitions, and customizable step icons. |

### Panels, activity, cards & notifications

| Component | Import | Description |
|-----------|--------|-------------|
| [Comments Panel](https://ui.kivacore.com/docs/web/components/comments-panel/llms.txt) | `@kivacore/ui/components/comments-panel` | Comments Panel component. |
| [Contact Activity Panel](https://ui.kivacore.com/docs/web/components/contact-activity-panel/llms.txt) | `@kivacore/ui/components/contact-activity-panel` | Contact Activity Panel component. |
| [Record Activity Panel](https://ui.kivacore.com/docs/web/components/record-activity-panel/llms.txt) | `@kivacore/ui/components/record-activity-panel` | Record Activity Panel component. |
| [File Attachment Panel](https://ui.kivacore.com/docs/web/components/file-attachment-panel/llms.txt) | `@kivacore/ui/components/file-attachment-panel` | File Attachment Panel component. |
| [Notifications Panel](https://ui.kivacore.com/docs/web/components/notifications-panel/llms.txt) | `@kivacore/ui/components/notifications-panel` | Notifications Panel component with multiple variants and sizes. |
| [Notification Stack](https://ui.kivacore.com/docs/web/components/notification-stack/llms.txt) | `@kivacore/ui/components/notification-stack` | A stacked notification card system with swipe-to-dismiss gestures, auto-pagination, action buttons, and animated transitions. |
| [Log Activity Form](https://ui.kivacore.com/docs/web/components/log-activity-form/llms.txt) | `@kivacore/ui/components/log-activity-form` | Log Activity Form component. |
| [Pricing Engine Panel](https://ui.kivacore.com/docs/web/components/pricing-engine-panel/llms.txt) | `@kivacore/ui/components/pricing-engine-panel` | Pricing Engine Panel component. |
| [Record Sharing](https://ui.kivacore.com/docs/web/components/record-sharing/llms.txt) | `@kivacore/ui/components/record-sharing` | Record Sharing component. |
| [Awesome Card](https://ui.kivacore.com/docs/web/components/awesome-card/llms.txt) | `@kivacore/ui/components/awesome-card` | A card with a hatched-stripe header and an inset content area, perfect for displaying stats and metrics. |
| [Awesome Stats](https://ui.kivacore.com/docs/web/components/awesome-stats/llms.txt) | `@kivacore/ui/components/awesome-stats` | Data-driven metric cards with grid, flex, and animated tabs layouts. |

### Messaging, chat & AI

| Component | Import | Description |
|-----------|--------|-------------|
| [Email Composer](https://ui.kivacore.com/docs/web/components/email-composer/llms.txt) | `@kivacore/ui/components/email-composer` | Rich text email composer with sender-account picker, formatting toolbar, recipients, attachments, and i18n support. |
| [Instant Message Composer](https://ui.kivacore.com/docs/web/components/instant-message-composer/llms.txt) | `@kivacore/ui/components/instant-message-composer` | Composer for SMS and WhatsApp with channel switching, recipient chips, attachments, and SMS character counting. |
| [Team Chat Channel](https://ui.kivacore.com/docs/web/components/team-chat-channel/llms.txt) | `@kivacore/ui/components/team-chat-channel` | Team Chat Channel component. |
| [Editor Agent](https://ui.kivacore.com/docs/web/components/editor-agent/llms.txt) | `@kivacore/ui/components/editor-agent` | Editor Agent component (embeddable AI assistant drawer for the code/template editors). |

### Editors, code workbenches & media

| Component | Import | Description |
|-----------|--------|-------------|
| [HTML Template Editor](https://ui.kivacore.com/docs/web/components/html-template-editor/llms.txt) | `@kivacore/ui/components/html-template-editor` | WYSIWYG document editor for authoring Handlebars-aware HTML templates (quotes, invoices, reports). Word-style A4 page surface, tabs (Visual / Code / Data / Preview / PDF), variable & helper chips, slash-style triggers, and a data-driven Table dialog where users discover JSON paths, configure columns, and write free-form sum / aggregate expressions per row. |
| [Handlebars Editor](https://ui.kivacore.com/docs/web/components/handlebars-editor/llms.txt) | `@kivacore/ui/components/handlebars-editor` | A three-pane workbench for writing and rendering Handlebars templates — a JSON input pane, a template editor with IntelliSense, and a live output pane with HTML preview. |
| [Jsonata Editor](https://ui.kivacore.com/docs/web/components/jsonata-editor/llms.txt) | `@kivacore/ui/components/jsonata-editor` | A three-pane workbench for writing and evaluating JSONata expressions — a JSON input pane, an expression editor with IntelliSense, and a live result pane. |
| [Simple Markdown Editor](https://ui.kivacore.com/docs/web/components/simple-markdown-editor/llms.txt) | `@kivacore/ui/components/simple-markdown-editor` | Simple Markdown Editor component with multiple variants and sizes. |
| [Image Editor](https://ui.kivacore.com/docs/web/components/image-editor/llms.txt) | `@kivacore/ui/components/image-editor` | An image editor with crop, brightness, saturation, contrast, and hue adjustments, supporting rectangle and circle stencils with zoom controls. |
| [Map](https://ui.kivacore.com/docs/web/components/map/llms.txt) | `@kivacore/ui/components/map` | Interactive map component built on Leaflet with SSR-safe lazy loading, theme-aware tiles, marker clustering, drawing tools, custom controls, and geolocation. |

### Adaptive Cards (Microsoft)

| Component | Import | Description |
|-----------|--------|-------------|
| [Adaptive Card](https://ui.kivacore.com/docs/web/components/adaptive-card/llms.txt) | `@kivacore/ui/components/adaptive-card` | Renderer for Microsoft's Adaptive Cards 1.5 schema. Surfaces LLM-generated and Microsoft Teams payloads as native Kiva UI with stateful inputs, validation, nested ShowCards, and action dispatch. |
| [Adaptive Card Designer](https://ui.kivacore.com/docs/web/components/adaptive-card-designer/llms.txt) | `@kivacore/ui/components/adaptive-card-designer` | Visual drag-and-drop designer for Microsoft Adaptive Cards 1.5 / 1.6 payloads. Three-pane editor (toolbox · canvas · structure / properties) with paired JSON editors, live preview, undo / redo, and theme / width controls — backed by the in-repo Adaptive Card renderer. |

### Dialogs & data wizards

| Component | Import | Description |
|-----------|--------|-------------|
| [Create Record Dialog](https://ui.kivacore.com/docs/web/components/create-record-dialog/llms.txt) | `@kivacore/ui/components/create-record-dialog` | Create Record Dialog component with multiple variants and sizes. |
| [Record Delete Confirm Dialog](https://ui.kivacore.com/docs/web/components/record-delete-confirm-dialog/llms.txt) | `@kivacore/ui/components/record-delete-confirm-dialog` | Record Delete Confirm Dialog component. |
| [Delete Confirm Dialog](https://ui.kivacore.com/docs/web/components/delete-confirm-dialog/llms.txt) | `@kivacore/ui/components/delete-confirm-dialog` | Delete Confirm Dialog component with multiple variants and sizes. |
| [Data Import Wizard](https://ui.kivacore.com/docs/web/components/data-import-wizard/llms.txt) | `@kivacore/ui/components/data-import-wizard` | Multi-step modal wizard that turns an Excel/CSV upload into Kiva data source records — drag-drop, auto-mapped column→field assignment, per-type config, value-renderer preview, and a result summary. |
| [Dummy Data Generator](https://ui.kivacore.com/docs/web/components/dummy-data-generator/llms.txt) | `@kivacore/ui/components/dummy-data-generator` | Multi-step modal wizard that generates Kiva-compatible sample records — per-field strategies (text/number/date/enum/relation), value-renderer preview, and an opt-in batch save to the data source. |
| [Awesome Dialog](https://ui.kivacore.com/docs/web/components/awesome-dialog/llms.txt) | `@kivacore/ui/components/awesome-dialog` | Awesome Dialog component. |

---

# Kiva-connected components

These require an authenticated `@kivacore/api-client` (passed as a `client` prop or wired through the matching `useKiva*` hook). Their docs live under `web/kiva/`.

| Component | Import | Description |
|-----------|--------|-------------|
| [Bulk Update Dialog](https://ui.kivacore.com/docs/web/kiva/bulk-update-dialog/llms.txt) | `@kivacore/ui/components/bulk-update-dialog` | Bulk Update Dialog component (apply a field change across many selected records). |
| [Contact Channels Panel](https://ui.kivacore.com/docs/web/kiva/contact-channels-panel/llms.txt) | `@kivacore/ui/components/contact-channels-panel` | A Kiva-backed panel for managing a record's contact channels, the append-only consent ledger and the validation engine. |
| [Kiva Agent](https://ui.kivacore.com/docs/web/kiva/kiva-agent/llms.txt) | `@kivacore/ui/components/kiva-agent` | AI-powered conversational agent component with chat, action panel, and trigger modes. |
| [Kiva Data Export Menu](https://ui.kivacore.com/docs/web/kiva/kiva-data-export-menu/llms.txt) | `@kivacore/ui/components/kiva-data-export-menu` | Kiva Data Export Menu component with multiple variants and sizes. |
| [Kiva Query Builder](https://ui.kivacore.com/docs/web/kiva/kiva-query-builder/llms.txt) | `@kivacore/ui/components/kiva-query-builder` | Visual query builder for Kiva data sources — filters, columns, sorting, calculations, formulas, pivots, and child queries. |
| [DSQL Editor](https://ui.kivacore.com/docs/web/kiva/dsql-editor/llms.txt) | `@kivacore/ui/components/dsql-editor` | A two-pane workbench for writing and running DSQL (security-scoped SQL) over Kiva data sources, with a result grid and an embedded AI agent. |
| [Record PDF Export](https://ui.kivacore.com/docs/web/kiva/record-pdf-export/llms.txt) | `@kivacore/ui/components/record-pdf-export` | A three-step wizard (Select a Template → Preview → PDF) that renders a Kiva data source record to PDF using its saved HTML templates, with an optional editable-template mode. |

---

# Hooks

`@kivacore/ui` ships generic context hooks (formatting, i18n, click-outside, export) and a large family of `useKiva*` data hooks that wire a component to a Kiva data source in one call. The full catalog — descriptions, imports, and `llms.txt` links — is in **[references/hooks-catalog.md](references/hooks-catalog.md)**.

Quick map of the highest-value data hooks:

- `useKivaDataGrid` / `useKivaDataTable` / `useKivaDataGallery` → list pages.
- `useKivaFormView` → create/edit/view record forms.
- `useKivaKanban`, `useKivaCalendar`, `useKivaMapView`, `useKivaPivotGrid`, `useKivaPivotCalendar`, `useKivaPivotFilter` → the matching visualization components.
- `useKivaTenant` → mount once to enable tenant-aware date/number formatting everywhere.
- `useKivaFieldComponent` → resolve the right input/renderer/cell for any field type.

---

## Notes

- This catalog is **web (`@kivacore/ui`) only**. React Native components ship from `@kivacore/ui-native` (`@kivacore/rn-<name>`) and are documented under `https://ui.kivacore.com/docs/native/…` (see `https://ui.kivacore.com/llms-native.txt`).
- Descriptions are mirrored from each page's docs frontmatter. A terse "X component with multiple variants and sizes." line means the page itself carries the detailed API — always fetch the `llms.txt` page before implementing.
- Components are distributed via a self-hosted shadcn registry; in a Kiva app you typically already have `@kivacore/ui` as a dependency, so `import` directly. Use `kiva-ui add …` when copying source into a standalone shadcn-style project.

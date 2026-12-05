# Library map

What Vipengele ships that a dashboard reaches for. Names here are a map, not an API reference: read
the package's `README.md`, the component's `.tsx` (props carry doc comments) and its Storybook
story before using one. A list like this goes stale; the source does not. When a component you
expect is missing from the package's `src/index.ts`, treat it as a gap
([extending-the-library.md](extending-the-library.md)).

## Packages

| Package | Holds | Use for |
| --- | --- | --- |
| `@vipengele/react` | `<Vipengele>` | The one root: mounts theme, locale and telemetry providers |
| `@vipengele/react-tokens` | `createTheme`, `ThemeProvider`, `useColorMode`, `LocaleProvider` | The seed that themes everything; colour-mode control |
| `@vipengele/react-ui` | Components (below) | Structure, controls, tiles, tables, states |
| `@vipengele/react-charts` | `LineChart`, `AreaChart`, `StackedBarChart` | Charts with axes, tooltip, legend, zoom |
| `@vipengele/react-icons` | Curated `lucide-react` re-exports and `Icon` | Icons; import from here, not from `lucide-react` |

React 19 is required. `react-charts` takes `react-tokens` as a peer at a published range; check
its `package.json` for the minimum (the status colour roles need a recent one).

## Components by dashboard job

**Page structure**: `Stack` (vertical), `Inline` (horizontal, wrapping), `Grid` and `GridItem`
(fixed columns or auto-fit from a column-width scale), `Center` (caps content width from a width
scale), `AspectRatio`, `Card`, `Toolbar`, `TopNav`, `SideNav`, `Breadcrumbs`, `Tabs`, `Disclosure`,
`Accordion`. Layout primitives take token names (`gap="space-3"`), never lengths.

**Headline numbers**: `StatTile` (eyebrow label, monospace value, supporting line, status tone with
a required `toneLabel`, a `visual` slot) and `Sparkline` (axis-less line; goes in the `visual` slot
or a table cell). `Progress` for a bounded quantity.

**Charts**: `LineChart` for trends, `AreaChart` for volume over time, `StackedBarChart` for
composition over discrete buckets. They accept series, reference lines, vertical markers, shaded
gap ranges, formatters, a `status` (loading, empty, error) with overridable `messages`, and zoom on
the continuous ones. Series colour is a role (`chart-1..6`, `success`, `danger`, `warning`, `info`,
`neutral`), which is how a series keeps its meaning across themes. Recharts never appears in the
public API; do not import it directly in a dashboard.

**Tables and lists**: `DataTable` (sorting, selection, resizable columns, infinite scroll as a
virtualized mode), `Table`, `Pagination`, `Tree`, `Tag`, `Badge`, `Avatar`.

**Filters and ranges**: `DateRangeField`, `DateField`, `DateTimeRangeField`, `RangeCalendar`,
`Calendar`, `SegmentedControl` (preset ranges: 7d / 30d / 90d), `Dropdown`, `TextField`, `Checkbox`,
`RadioGroup`, `Toggle`, `Slider`, `NumberInput`, `FormField`, `FieldSet`.

**Actions and overlays**: `Button`, `ButtonGroup`, `Menu` and `MenuButton`, `ContextMenu`,
`Popover`, `Tooltip`, `Dialog`, `ConfirmDialog`, `Drawer` (a detail panel beside a list), `Toast`
and `ToastRegion`.

**States**: `Skeleton`, `Spinner`, `StatePanel` (empty, error and similar variants), `ErrorBoundary`.

**Theme controls**: `ThemeToggle`.

## Theming in a dashboard

- Mount `<Vipengele theme={createTheme({...})}>` once at the root. Override seeds (accent, status
  colours, ink, surface, radius, fonts); do not hand-author derived values.
- Custom CSS reads role tokens through `var()`: `--vpg-ink`, `--vpg-ink-muted`, `--vpg-surface`,
  `--vpg-border`, `--vpg-accent`, `--vpg-danger` / `-success` / `-warning` / `-info` (each with
  `-wash` and `-light`/`-dark` variants), `--vpg-chart-1..6`, `--vpg-space-*`, `--vpg-radius*`,
  `--vpg-font-size-*`, `--vpg-duration-*`.
- Colour mode is driven by the tokens' own stylesheet (`data-vpg-mode`, `useColorMode`). A custom
  component that reads tokens bare follows it automatically; one that assigns a colour inline, or
  hard-codes a hex, breaks in dark mode.
- A product that already has its own semantic names maps them onto `--vpg-*` through an alias layer
  (a class passed to the provider), not by forking tokens.

# Daily Calendar (Deneb) — High-Level Design

**Status:** Reusable template
**Audience:** Report consumers (business), report authors (BI developers)
**Scope:** Single-month daily calendar showing one measure and one comparison value per day; template [calendar-daily.json](./calendar-daily.json)

## Purpose

Managers who track a daily figure through the month (orders, sales, quotes, activity) need to see each day's result in calendar form and compare it with a reference value for the same day, such as the same period last year or budget.

The Daily Calendar is a Power BI visual built on Deneb (Vega-Lite). It draws one month as a grid of days, with the day's value in the centre of each cell and the comparison value in the corner. The specification is generic: it reads three fields by fixed names, so the same specification serves any number of calendars, each bound to different measures in the visual's field well.

## Requirements

| ID | Requirement |
|---|---|
| R1 | Show one calendar month as a grid of weeks, with every day of the month drawn even when it has no data |
| R2 | Show the day's value in the centre of each cell |
| R3 | Show a comparison value in the top-left corner of each cell, visually distinct from the day number |
| R4 | Show the day number in the top-right corner of each cell |
| R5 | Show the month and year, and the month total, in a header aligned to the grid |
| R6 | Support any comparison measure that returns a value per day (prior period by date, prior period by work day, budget, target) |
| R7 | Clicking a day cross-filters other visuals on the page; Ctrl/Shift-click selects several days; the header total reflects the selected days |
| R8 | Hovering a day shows the date, value, comparison and variance |
| R9 | Colours follow the report theme |
| R10 | One specification serves all calendars; measures are bound in the visual's field well, not in code |

## Goals and non-goals

**Goals**

- A clean, legible daily calendar consistent with the report's theme and typography.
- A comparison value that sits alongside each day without competing with it.
- A single template that report authors can reuse for any daily measure.

**Non-goals**

- Multi-month or year views.
- Settings in the Power BI Format pane. Deneb cannot expose specification settings there; see [Settings](#settings).
- Report-page tooltips. Hover detail is provided by the visual's own tooltip.
- Calculating the comparison. The comparison logic (prior period, work-day alignment, budget) belongs in the semantic model; see [Comparison measures](#comparison-measures).

## What this delivers

- A month calendar for any daily measure, with a comparison value on each day.
- A month total in the header that updates with the selected days.
- Click-to-filter on days, consistent with other visuals.
- Theme-aware colours and a small set of documented settings.
- One template file, reused unchanged across calendars.
## How users will work

1. Open the report page. The calendar shows the month in the page's date context.
2. Read each day's value against the comparison in the corner.
3. Hover a day for the date, value, comparison and variance.
4. Click a day to filter the rest of the page to that date; Ctrl/Shift-click to add days. Selected days are outlined, other days are dimmed, and the header total shows the selected days only.
5. Click an empty area of the calendar to clear the selection.

## Roadmap

### Comparison total in the header

- Show the comparison's month total beside the value total.
- Requires summing `Comparison` in a header layer; no model change.

### Report-page tooltip

- Show a Power BI tooltip page on hover, if Deneb's tooltip support allows it.

### Multi-month view

- Small multiples of months for a quarter or year, using a month facet.

---

## Technical design

This section is for report authors and describes how the calendar is built, bound to data and maintained.

### Solution shape

- One Deneb visual per calendar, all using the identical Vega-Lite specification from [calendar-daily.json](./calendar-daily.json). Built and tested on Deneb 2.0 (Vega-Lite 6).
- Three fields per visual, renamed in the Values well to `Date`, `Value` and `Comparison`. The specification references only these names.
- The date field comes from a date table filtered to the month of interest; the two measures return one value per day.
- All comparison logic lives in DAX measures. The specification only displays, totals and compares the two values.
- Tunable values are `params` at the top of the specification.

### Architecture

```mermaid
%%{init: {'themeVariables': {'edgeLabelBackground': 'transparent'}}}%%
flowchart TB
    subgraph MODEL["Semantic model"]
        direction LR
        DATE["Date table<br/>(month in context)"]
        VAL["Value measure"]
        CMP["Comparison measure<br/>(prior period, budget, target)"]
    end

    subgraph VISUAL["Deneb visual (per calendar)"]
        direction LR
        WELL["Values well<br/>Date, Value, Comparison"]
        SPEC["Vega-Lite spec<br/>transforms + layers"]
    end

    REPO["calendar-daily.json<br/>(template)"]
    PAGE["Other visuals on the page"]

    DATE -- "days" --> WELL
    VAL -- "Value" --> WELL
    CMP -- "Comparison" --> WELL
    WELL --> SPEC
    SPEC -- "cross-filter (Date)" --> PAGE
    REPO -. "copied into visual" .- SPEC

    classDef dom fill:none,stroke:#5b8def,color:#1b2a44,stroke-width:1.5px;
    class MODEL,VISUAL dom;
```

### Data contract

| Field (renamed) | Bind to | Type | Notes |
|---|---|---|---|
| `Date` | Date column of a date table | Date | Use the column, not the date hierarchy. Rows with a blank date are ignored. |
| `Value` | Daily measure | Number | Centre value and header total. The header total is the sum of the daily values, so the measure should be additive across days. |
| `Comparison` | Daily comparison measure | Number | Corner value, tooltip and variance. Blank values show an empty corner. |

Rename each field in the Values well (right-click → *Rename for this visual*). Deneb passes the renamed names to the specification.

Power BI omits days where every measure is blank; the specification redraws them so the grid is always a full month. If dates from more than one month are present, only the earliest month is drawn.

### Comparison measures

The calendar displays whatever the `Comparison` measure returns for each day. Common patterns:

| Pattern | Mapping | Non-work days |
|---|---|---|
| Prior period by date | Same calendar date last year (for example `EDATE(date, -12)` applied with `TREATAS`) | Last year's actual value for that date |
| Prior period by work day | Work day *N* of the month maps to work day *N* of the same month last year, using a work-day-of-month column on the date table | Blank, so values aren't repeated across weekends |
| Budget or target | Daily phasing of the budget or target | As phased |

For the work-day pattern:

- Last year's non-work-day activity should be assigned to a work day (typically the next one), so nothing is lost.
- The mapping is one-to-one. When the two months have different work-day counts, the unmatched day has no counterpart: if the current month is shorter, last year's final work day is not shown; if it is longer, the current month's final work day has no comparison.
- Filter the current-period mapping to work days only, so non-work days return blank rather than repeating the previous work day's comparison.

### Rendering pipeline

| Stage | Transforms | Output |
|---|---|---|
| Field mapping | `calculate` | `_date`, `_value`, `_corner` from `Date`, `Value`, `Comparison` |
| Month selection | `filter`, `joinaggregate` | Rows for the earliest month present |
| Full month | `impute` on day 1–31, `filter` on days in month | One row per day, including days Power BI omitted |
| Grid position | `calculate` | `_col` (weekday) and `_row` (week of month), Monday- or Sunday-first |
| Selection state | `calculate`, `joinaggregate` | `_isOn`, `_anyOn`, `_dim` from Deneb's `__selected__` field |
| Labels | `calculate` | Formatted value, comparison, variance, colour and tooltip date |

| Layer | Mark | Purpose |
|---|---|---|
| 1 | `rect` | Day cell with border |
| 2 | `rect` | Shaded day-number tab (top-right) |
| 3 | `text` | Day number |
| 4 | `text` | Comparison value (top-left) |
| 5 | `text` | Day value (centre) |
| 6 | `rect` | Selection outline (selected days only) |
| 7 | `text` | Month and year (header, left) |
| 8 | `text` | Month or selection total (header, right) |

### Settings

Settings are `params` at the top of the specification. Colours using `pbiColor()` follow the report theme (index 0 = theme colour 1).

| Param | Default | Purpose |
|---|---|---|
| `weekStartsMonday` | `true` | Week layout and day headings |
| `compactNumbers` | `false` | `true` shows 436k / 1.25M instead of whole numbers |
| `colorByComparison` | `false` | `true` colours the day value above/below the comparison |
| `showMonthTitle` / `showTotal` | `true` | Header month and total |
| `showDayBadge` | `true` | Shaded tab behind the day number |
| `dayBadgeFill`, `dayBadgeWidth`, `dayBadgeHeight` | `#E6EAEB`, 17, 13 | Day tab appearance; widen if `dayFontSize` increases |
| `valueFontSize`, `valueFontWeight` | 12, 600 | Day value text |
| `cornerFontSize`, `dayFontSize`, `monthTitleFontSize` | 9, 9, 13 | Other text sizes |
| `valueColor`, `monthTitleColor`, `totalColor`, `selectedColor` | `pbiColor(1)` | Theme colour 2 |
| `colorAbove`, `colorBelow` | `pbiColor(0)`, `pbiColor(2)` | Used only when `colorByComparison` is on |
| `cornerColor`, `dayColor`, `borderColor`, `cellFill` | Fixed greys / white | Neutral elements |
| `dimOpacity` | 0.3 | Opacity of unselected days while a selection is active |

Tooltip titles (`Actual`, `Comparison`) are set in the top-level `encoding.tooltip`.

### Interactivity

- **Cross-filtering:** Deneb *Project setup* → *Expose cross-filtering values for dataset rows* (`enableSelection = true`), simple mode. Clicks resolve to the underlying `Date` row; days created by the impute step cannot be selected.
- **Cross-highlighting:** off (`enableHighlight = false`); the visual uses the Power BI filter context instead.
- **Tooltips and context menu:** on.

### Adding a calendar to a report

1. Add a Deneb visual and add the date column and two measures to **Values**.
2. Rename the fields to `Date`, `Value` and `Comparison`.
3. Open the Deneb editor, create a Vega-Lite specification and paste [calendar-daily.json](./calendar-daily.json) without the `$schema` line.
4. Turn on cross-filtering in *Project setup* if required.
5. Set the visual title to describe the measure and comparison, and size the visual so each day cell is at least about 60 pixels wide for whole numbers.

When the template changes, update every calendar so they stay identical. For PBIP projects, the specification is stored as a single-quoted literal in `visual.objects.vega[0].properties.jsonSpec` of each `visual.json` (with `'` doubled); save in Power BI Desktop, update the files, then select **Apply external changes**.

### Testing

- **Rendering:** load the specification in a local HTML page with Vega 6, Vega-Lite 6 and vega-embed 7, inline sample rows (`Date` as a JavaScript `Date`, `Value`, `Comparison`, `__selected__`), and a stub `pbiColor` that returns a theme palette. Check a full month, missing days, a selection, and seven-digit values at the target visual size.
- **Measures:** check the comparison measure day by day against an independent calculation, and check that non-work days behave as intended.
- **Totals:** confirm the sum of `Value` over the month equals the measure's month total.

### Known limitations

- One month per visual.
- Seven-digit comparison values are tight beside the day tab at small visual sizes; reduce `cornerFontSize` if needed.
- After a Deneb upgrade, a browser can serve a cached older version and show a blank visual; clearing the site's browser data resolves it.

General Deneb practices are in the folder [README](../README.md#learnings-deneb-20-in-this-report).

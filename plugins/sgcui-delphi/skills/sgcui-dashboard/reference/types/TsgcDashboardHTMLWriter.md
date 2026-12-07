# TsgcDashboardHTMLWriter

kind: class
unit: sgcDashboard_HTML

## Overview

**Unit:** sgcDashboard_HTML

**TsgcDashboardHTMLWriter** builds the page of Publish to Web. It is framework neutral and part of every edition. The dashboards fill it in AsHTML, SaveToHTML and SaveToHTMLStream. Call FillHTMLWriter of a dashboard to get a filled writer and change it before the page is written, or fill it yourself in a program with no user interface. The writer owns its tiles and its options.

### TsgcDashboardHTMLOptions

A TPersistent with Assign, the type of the **HTMLOptions** property of the dashboards. In .NET a class with Assign(aSource).

| Property | Type | Description |
| --- | --- | --- |
| Title | string | The title of the page and its `<h1>`. Empty uses the print title of the dashboard. |
| Theme | TsgcDashboardHTMLTheme | `dhtLight`, `dhtDark` or `dhtFollow` (default): a light and a dark drawing switched by `prefers-color-scheme`. |
| IncludeBreakpoints | Boolean | True by default. One media query per breakpoint when the breakpoints are enabled. |
| RefreshURL | string | When set, a script fetches this URL every RefreshSeconds and replaces the body of the page. |
| RefreshSeconds | Integer | 60 by default. |
| EmbedFonts | Boolean | False by default. Embeds Roboto Regular and Bold as `data:` URLs. |

### TsgcDashboardHTMLTile

| Property | Type | Description |
| --- | --- | --- |
| Caption | string | The title of the tile, written as a visually hidden `<h2>`. |
| AltText | string | The `aria-label` and `<title>` of the drawing. Empty uses Caption. |
| Kind | string | Written as `data-kind`, for example `'chart'`, `'gauge'`, `'kpi'` or `'grid'`. |
| Cell, MediumCell, CompactCell | TsgcDashboardCell | The place of the tile in the wide, medium and compact grid. |
| MediumVisible, CompactVisible | Boolean | False hides the tile in that breakpoint. |
| Width, Height | Integer | The size of the drawing. |
| SVGLight, SVGDark | string | The drawing of the tile with the light and the dark theme, as nested `<svg>` elements (see sgcDashboardHTMLSVGFragment). `dhtLight` writes SVGLight, `dhtDark` writes SVGDark and `dhtFollow` writes both. |

### Routines

| Routine | Description |
| --- | --- |
| sgcDashboardHTMLSVGFragment(aSVG, aX, aY) | Turns a complete SVG document, for example TsgcUICanvas_SVG.SaveToString, into a nested `<svg>` element placed at aX, aY. The XML declaration and the namespace attributes are removed. |
| sgcDashboardHTMLWriteStream(aStream, aHTML) | Writes a page returned by AsHTML to a stream as UTF-8 bytes. |

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Options: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](./TsgcDashboardHTMLOptions.md) | The title, the theme, the breakpoints, the refresh and the fonts of the page. |
| `Filters: TStrings` | `TStrings` | The filter chips, one text per chip. List<string> in .NET. |
| `Columns: Integer` | `Integer` | The grid of the page. |
| `RowHeight: Integer` | `Integer` | The grid of the page. |
| `Gap: Integer` | `Integer` | The grid of the page. |
| `Padding: Integer` | `Integer` | The grid of the page. |
| `BreakpointsEnabled: Boolean` | `Boolean` | The breakpoints of the page. |
| `CompactWidth: Integer` | `Integer` | The breakpoints of the page. |
| `MediumWidth: Integer` | `Integer` | The breakpoints of the page. |
| `CompactColumns: Integer` | `Integer` | The breakpoints of the page. |
| `MediumColumns: Integer` | `Integer` | The breakpoints of the page. |
| `TileCount: Integer (read-only)` | `Integer` | Read only. The tiles in reading order. Tiles(aIndex) is a method in .NET. |
| `Tiles[Index: Integer]: TsgcDashboardHTMLTile (read-only)` | [TsgcDashboardHTMLTile](./TsgcDashboardHTMLTile.md) | Read only. The tiles in reading order. Tiles(aIndex) is a method in .NET. |

## Methods

```pascal
function AddTile: TsgcDashboardHTMLTile;
procedure Clear;
procedure SetGrid(aColumns, aRowHeight, aGap, aPadding: Integer);
procedure SetBreakpoints(aBreakpoints: TsgcDashboardBreakpoints);
function AsHTML: string;
procedure SaveToStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
```

| Methods | Description |
| --- | --- |
| `AddTile` | Adds a tile at the end and returns it. |
| `Clear` | Removes the tiles. The filter chips and the options are kept. |
| `SetGrid` | Sets the grid of the page. |
| `SetBreakpoints` | Copies the settings of a TsgcDashboardBreakpoints. |
| `AsHTML` | The page. |
| `SaveToStream` | Writes the page as ASCII bytes. |
| `SaveToFile` | Writes the page as ASCII bytes. |

## Method details

### AddTile

Adds a tile at the end and returns it.

```pascal
function AddTile: TsgcDashboardHTMLTile;
```

```cpp
TsgcDashboardHTMLTile * __fastcall AddTile();
```

**Returns:** TsgcDashboardHTMLTile

### Clear

Removes the tiles. The filter chips and the options are kept.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### SetGrid

Sets the grid of the page.

```pascal
procedure SetGrid(aColumns, aRowHeight, aGap, aPadding: Integer);
```

```cpp
void __fastcall SetGrid(int aColumns, int aRowHeight, int aGap, int aPadding);
```

### SetBreakpoints

Copies the settings of a TsgcDashboardBreakpoints.

```pascal
procedure SetBreakpoints(aBreakpoints: TsgcDashboardBreakpoints);
```

```cpp
void __fastcall SetBreakpoints(TsgcDashboardBreakpoints * aBreakpoints);
```

### AsHTML

The page.

```pascal
function AsHTML: string;
```

```cpp
UnicodeString __fastcall AsHTML();
```

**Returns:** string

### SaveToStream

Writes the page as ASCII bytes.

```pascal
procedure SaveToStream(aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TStream * aStream);
```

### SaveToFile

Writes the page as ASCII bytes.

```pascal
procedure SaveToFile(const aFileName: string);
```

```cpp
void __fastcall SaveToFile(const UnicodeString aFileName);
```


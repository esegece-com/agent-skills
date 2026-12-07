# TsgcDashboardHTMLWriter

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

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

### .NET

The same classes in the esegece.sgcDashboard namespace and assembly. TsgcDashboardHTMLTheme is an enum, Filters is a List<string>, Tiles(aIndex) is a method, and the routines are static methods of the class sgcDashboard_HTML.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool BreakpointsEnabled { get; set; }` | `bool` | The breakpoints of the page. |
| `int Columns { get; set; }` | `int` | The grid of the page. |
| `int CompactColumns { get; set; }` | `int` | The breakpoints of the page. |
| `int CompactWidth { get; set; }` | `int` | The breakpoints of the page. |
| `List<string> Filters { get; set; }` | `List<string>` | The filter chips, one text per chip. List<string> in .NET. |
| `int Gap { get; set; }` | `int` | The grid of the page. |
| `int MediumColumns { get; set; }` | `int` | The breakpoints of the page. |
| `int MediumWidth { get; set; }` | `int` | The breakpoints of the page. |
| `TsgcDashboardHTMLOptions Options { get; set; }` | [TsgcDashboardHTMLOptions](TsgcDashboardHTMLOptions.md) | The title, the theme, the breakpoints, the refresh and the fonts of the page. |
| `int Padding { get; set; }` | `int` | The grid of the page. |
| `int RowHeight { get; set; }` | `int` | The grid of the page. |
| `int TileCount { get; }` | `int` | Read only. The tiles in reading order. Tiles(aIndex) is a method in .NET. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcDashboardHTMLTile AddTile()` | [TsgcDashboardHTMLTile](TsgcDashboardHTMLTile.md) | Adds a tile at the end and returns it. |
| `string AsHTML()` | `string` | The page. |
| `void Clear()` | `void` | Removes the tiles. The filter chips and the options are kept. |
| `void SaveToFile(string aFileName)` | `void` | Writes the page as ASCII bytes. |
| `void SaveToStream(Stream aStream)` | `void` | Writes the page as ASCII bytes. |
| `void SetBreakpoints(TsgcDashboardBreakpoints aBreakpoints)` | `void` | Copies the settings of a TsgcDashboardBreakpoints. |
| `void SetGrid(int aColumns, int aRowHeight, int aGap, int aPadding)` | `void` | Sets the grid of the page. |
| `TsgcDashboardHTMLTile Tiles(int aIndex)` | [TsgcDashboardHTMLTile](TsgcDashboardHTMLTile.md) | Read only. The tiles in reading order. Tiles(aIndex) is a method in .NET. |


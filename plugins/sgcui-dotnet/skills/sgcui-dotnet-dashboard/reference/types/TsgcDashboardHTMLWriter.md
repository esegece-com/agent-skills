# TsgcDashboardHTMLWriter

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

## Properties

| Property | Type |
| --- | --- |
| `bool BreakpointsEnabled { get; set; }` | `bool` |
| `int Columns { get; set; }` | `int` |
| `int CompactColumns { get; set; }` | `int` |
| `int CompactWidth { get; set; }` | `int` |
| `List<string> Filters { get; set; }` | `List<string>` |
| `int Gap { get; set; }` | `int` |
| `int MediumColumns { get; set; }` | `int` |
| `int MediumWidth { get; set; }` | `int` |
| `TsgcDashboardHTMLOptions Options { get; set; }` | [TsgcDashboardHTMLOptions](TsgcDashboardHTMLOptions.md) |
| `int Padding { get; set; }` | `int` |
| `int RowHeight { get; set; }` | `int` |
| `int TileCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcDashboardHTMLTile AddTile()` | [TsgcDashboardHTMLTile](TsgcDashboardHTMLTile.md) |
| `string AsHTML()` | `string` |
| `void Clear()` | `void` |
| `void SaveToFile(string aFileName)` | `void` |
| `void SaveToStream(Stream aStream)` | `void` |
| `void SetBreakpoints(TsgcDashboardBreakpoints aBreakpoints)` | `void` |
| `void SetGrid(int aColumns, int aRowHeight, int aGap, int aPadding)` | `void` |
| `TsgcDashboardHTMLTile Tiles(int aIndex)` | [TsgcDashboardHTMLTile](TsgcDashboardHTMLTile.md) |


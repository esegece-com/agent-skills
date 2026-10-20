# TsgcReport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReport (unit sgcReports_Model)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Author { get; set; }` | `string` |
| `string Keywords { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `string Name { get; set; }` | `string` |
| `Component Owner { get; }` | `Component` |
| `TsgcReportPages Pages { get; set; }` | [TsgcReportPages](../types/TsgcReportPages.md) |
| `bool RightToLeft { get; set; }` | `bool` |
| `TsgcReportStyles Styles { get; set; }` | [TsgcReportStyles](../types/TsgcReportStyles.md) |
| `string Subject { get; set; }` | `string` |
| `long Tag { get; set; }` | `long` |
| `string Title { get; set; }` | `string` |
| `TsgcReportUnits Units { get; set; }` | [TsgcReportUnits](../types/TsgcReportUnits.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object aSource)` | `void` |
| `void Clear()` | `void` |
| `double UnitsToPoints(double aValue)` | `double` |


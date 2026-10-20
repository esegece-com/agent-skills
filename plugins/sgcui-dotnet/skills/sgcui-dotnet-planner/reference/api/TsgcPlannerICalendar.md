# TsgcPlannerICalendar

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerICalendar (unit sgcPlanner_ICal)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `bool ExportUTC { get; set; }` | `bool` |
| `TsgcPlannerICalImportMode ImportMode { get; set; }` | [TsgcPlannerICalImportMode](../types/TsgcPlannerICalImportMode.md) |
| `TsgcPlannerICalWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) |
| `object Owner { get; }` | `object` |
| `string ProductId { get; set; }` | `string` |
| `int WarningCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ExportToFile(string aFileName)` | `void` |
| `void ExportToStream(Stream aStream)` | `void` |
| `string ExportToString()` | `string` |
| `void ImportFromFile(string aFileName)` | `void` |
| `void ImportFromStream(Stream aStream)` | `void` |
| `void ImportFromString(string aText)` | `void` |


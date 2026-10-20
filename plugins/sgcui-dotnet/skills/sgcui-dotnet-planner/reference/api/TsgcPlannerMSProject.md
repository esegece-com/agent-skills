# TsgcPlannerMSProject

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerMSProject (unit sgcPlanner_MSProject)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `TsgcPlannerMSProjectImportMode ImportMode { get; set; }` | [TsgcPlannerMSProjectImportMode](../types/TsgcPlannerMSProjectImportMode.md) |
| `TsgcPlannerMSProjectWarningEvent OnImportWarning { get; set; }` | [TsgcPlannerMSProjectWarningEvent](../types/TsgcPlannerMSProjectWarningEvent.md) |
| `object Owner { get; }` | `object` |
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


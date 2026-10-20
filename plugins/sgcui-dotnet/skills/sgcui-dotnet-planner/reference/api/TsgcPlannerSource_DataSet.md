# TsgcPlannerSource_DataSet

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner
host: none (model, shared by every host)
delphi: TsgcPlannerSource_DataSet (unit sgcPlanner_Source_DataSet)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `DataTable DataSet { get; set; }` | `DataTable` |
| `DataTable DependencyDataSet { get; set; }` | `DataTable` |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `TsgcPlannerSourceLoadItemEvent OnLoadItem { get; set; }` | [TsgcPlannerSourceLoadItemEvent](../types/TsgcPlannerSourceLoadItemEvent.md) |
| `DataTable ResourceDataSet { get; set; }` | `DataTable` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) |
| `bool WriteBack { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void Load()` | `void` |
| `void Refresh()` | `void` |


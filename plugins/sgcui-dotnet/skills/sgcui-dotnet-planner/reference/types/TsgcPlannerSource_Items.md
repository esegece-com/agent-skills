# TsgcPlannerSource_Items

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `object Dependencies { get; set; }` | `object` |
| `TsgcUIBindingList DependenciesList { get; set; }` | [TsgcUIBindingList](TsgcUIBindingList.md) |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](TsgcPlannerSourceItemFields.md) |
| `object Items { get; set; }` | `object` |
| `TsgcUIBindingList ItemsList { get; set; }` | [TsgcUIBindingList](TsgcUIBindingList.md) |
| `bool LiveUpdates { get; set; }` | `bool` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](TsgcPlannerSourceResourceFields.md) |
| `object Resources { get; set; }` | `object` |
| `TsgcUIBindingList ResourcesList { get; set; }` | [TsgcUIBindingList](TsgcUIBindingList.md) |
| `bool WriteBack { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `object ItemOf(string aId)` | `object` |
| `void Load()` | `void` |
| `void Refresh()` | `void` |


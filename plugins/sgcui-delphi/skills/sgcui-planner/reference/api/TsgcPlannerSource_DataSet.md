# TsgcPlannerSource_DataSet

unit: sgcPlanner_Source_DataSet

Add `sgcPlanner_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `DependencyDataSet: TDataSet` | `TDataSet` | `__property TDataSet * DependencyDataSet;` |
| `DependencyFields: TsgcPlannerSourceDependencyFields` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | `__property TsgcPlannerSourceDependencyFields * DependencyFields;` |
| `ItemFields: TsgcPlannerSourceItemFields` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | `__property TsgcPlannerSourceItemFields * ItemFields;` |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` |
| `ResourceDataSet: TDataSet` | `TDataSet` | `__property TDataSet * ResourceDataSet;` |
| `ResourceFields: TsgcPlannerSourceResourceFields` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | `__property TsgcPlannerSourceResourceFields * ResourceFields;` |
| `WriteBack: Boolean` | `Boolean` | `__property bool WriteBack;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnLoadItem: TsgcPlannerSourceLoadItemEvent` | [TsgcPlannerSourceLoadItemEvent](../types/TsgcPlannerSourceLoadItemEvent.md) | `__property TsgcPlannerSourceLoadItemEvent OnLoadItem;` |

## Methods

Delphi

```pascal
procedure Load;
procedure Refresh;
```

C++Builder

```cpp
void __fastcall Load();
void __fastcall Refresh();
```


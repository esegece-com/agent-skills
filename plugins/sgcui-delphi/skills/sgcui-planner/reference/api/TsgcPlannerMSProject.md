# TsgcPlannerMSProject

unit: sgcPlanner_MSProject

Add `sgcPlanner_MSProject` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `WarningCount: Integer (read-only)` | `Integer` | `__property int WarningCount /* read-only */;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `ImportMode: TsgcPlannerMSProjectImportMode` | [TsgcPlannerMSProjectImportMode](../types/TsgcPlannerMSProjectImportMode.md) | `__property TsgcPlannerMSProjectImportMode ImportMode;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnImportWarning: TsgcPlannerMSProjectWarningEvent` | [TsgcPlannerMSProjectWarningEvent](../types/TsgcPlannerMSProjectWarningEvent.md) | `__property TsgcPlannerMSProjectWarningEvent OnImportWarning;` |

## Methods

Delphi

```pascal
procedure ImportFromString(const aText: string);
procedure ImportFromStream(aStream: TStream);
procedure ImportFromFile(const aFileName: string);
function ExportToString: string;
procedure ExportToStream(aStream: TStream);
procedure ExportToFile(const aFileName: string);
```

C++Builder

```cpp
void __fastcall ImportFromString(const UnicodeString aText);
void __fastcall ImportFromStream(TStream * aStream);
void __fastcall ImportFromFile(const UnicodeString aFileName);
UnicodeString __fastcall ExportToString();
void __fastcall ExportToStream(TStream * aStream);
void __fastcall ExportToFile(const UnicodeString aFileName);
```


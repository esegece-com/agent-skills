# TsgcPlannerICalendar

unit: sgcPlanner_ICal

Add `sgcPlanner_ICal` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `WarningCount: Integer (read-only)` | `Integer` | `__property int WarningCount /* read-only */;` |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` |
| `ExportUTC: Boolean` | `Boolean` | `__property bool ExportUTC;` |
| `ImportMode: TsgcPlannerICalImportMode` | [TsgcPlannerICalImportMode](../types/TsgcPlannerICalImportMode.md) | `__property TsgcPlannerICalImportMode ImportMode;` |
| `ProductId: string` | `string` | `__property UnicodeString ProductId;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnImportWarning: TsgcPlannerICalWarningEvent` | [TsgcPlannerICalWarningEvent](../types/TsgcPlannerICalWarningEvent.md) | `__property TsgcPlannerICalWarningEvent OnImportWarning;` |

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


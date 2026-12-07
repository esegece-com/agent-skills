# TsgcGridAlarmLog

kind: class
unit: sgcGrid_Alarm

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcGridAlarmLogEntry (read-only)` | [TsgcGridAlarmLogEntry](./TsgcGridAlarmLogEntry.md) |
| `MaxCount: Integer` | `Integer` |

## Methods

```pascal
procedure Clear;
function Count: Integer;
function SaveToJSON: string;
procedure SaveToJSONFile(const aFileName: string);
function SaveToCSV(aDelimiter: Char = ','): string;
procedure SaveToCSVFile(const aFileName: string; aDelimiter: Char = ',');
```


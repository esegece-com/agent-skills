# TsgcGridLogModel

kind: class
unit: sgcGrid_Log

## Properties

| Delphi | Type |
| --- | --- |
| `Capacity: Integer` | `Integer` |
| `FilterLevels: TsgcGridLogLevels` | `TsgcGridLogLevels` |
| `FilterSources: TStrings` | `TStrings` |
| `FilterText: string` | `string` |
| `NotifyInterval: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetTime: TsgcGridLogGetTimeEvent` | [TsgcGridLogGetTimeEvent](./TsgcGridLogGetTimeEvent.md) |
| `OnChange: TsgcGridLogChangeEvent` | [TsgcGridLogChangeEvent](./TsgcGridLogChangeEvent.md) |
| `OnMessageError: TsgcGridLogErrorEvent` | [TsgcGridLogErrorEvent](./TsgcGridLogErrorEvent.md) |

## Methods

```pascal
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage: string; aTime: TDateTime): Int64;
function Append(aLevel: TsgcGridLogLevel; const aSource, aMessage, aProperties: string; aTime: TDateTime): Int64;
function AppendEntry(const aEntry: TsgcGridLogEntry): Int64;
procedure Clear;
procedure BeginUpdate;
procedure EndUpdate;
function Count: Integer;
function Entries(aIndex: Integer): TsgcGridLogEntry;
function FirstSeq: Int64;
function NextSeq: Int64;
function FindSeq(aSeq: Int64; out aEntry: TsgcGridLogEntry): Boolean;
function ViewCount: Integer;
function ViewEntry(aIndex: Integer): TsgcGridLogEntry;
function ViewSeq(aIndex: Integer): Int64;
function Matches(const aEntry: TsgcGridLogEntry): Boolean;
procedure SetMinLevel(aLevel: TsgcGridLogLevel);
function LevelCount(aLevel: TsgcGridLogLevel): Integer;
function DroppedCount: Int64;
class function GetProperty(const aEntry: TsgcGridLogEntry; const aName: string): string;
function GetTime: TDateTime;
procedure DispatchChanges;
procedure AddListener(aListener: TsgcGridLogChangeEvent);
procedure RemoveListener(aListener: TsgcGridLogChangeEvent);
procedure Lock;
procedure Unlock;
function SaveToText(aFilteredOnly: Boolean = False): string;
procedure SaveToTextFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToJSON(aFilteredOnly: Boolean = False): string;
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
function ApplyMessage(const aText: string): Integer;
function ApplyMessageNode(aNode: TsgcUIJSONNode): Integer;
function ApplyLiveMessage(aNode: TsgcUIJSONNode): Boolean;
```


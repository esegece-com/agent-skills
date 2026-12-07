# TsgcGridAlarmModel

kind: class
unit: sgcGrid_Alarm

## Properties

| Delphi | Type |
| --- | --- |
| `Alarms[Index: Integer]: TsgcGridAlarm (read-only)` | [TsgcGridAlarm](./TsgcGridAlarm.md) |
| `Log: TsgcGridAlarmLog (read-only)` | [TsgcGridAlarmLog](./TsgcGridAlarmLog.md) |
| `FilterPriorities: TsgcGridAlarmPriorities` | `TsgcGridAlarmPriorities` |
| `FilterStates: TsgcGridAlarmStates` | `TsgcGridAlarmStates` |
| `FilterText: string` | `string` |
| `KeepNormal: Boolean` | `Boolean` |
| `User: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnLog: TsgcGridAlarmLogEvent` | [TsgcGridAlarmLogEvent](./TsgcGridAlarmLogEvent.md) |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnGetTime: TsgcGridAlarmGetTimeEvent` | [TsgcGridAlarmGetTimeEvent](./TsgcGridAlarmGetTimeEvent.md) |
| `OnSound: TsgcGridAlarmSoundEvent` | [TsgcGridAlarmSoundEvent](./TsgcGridAlarmSoundEvent.md) |
| `OnStateChange: TsgcGridAlarmStateEvent` | [TsgcGridAlarmStateEvent](./TsgcGridAlarmStateEvent.md) |

## Methods

```pascal
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer): TsgcGridAlarm;
function RaiseAlarm(const aTag, aMessage: string; aPriority: Integer; aTime: TDateTime): TsgcGridAlarm;
function ClearAlarm(const aTag: string): Boolean;
function Acknowledge(const aTag: string): Boolean;
function Acknowledge(const aTag, aUser: string): Boolean;
function AcknowledgeAll: Integer;
function AcknowledgeAll(const aUser: string): Integer;
function Shelve(const aTag: string; aSeconds: Integer): Boolean;
function Shelve(const aTag: string; aSeconds: Integer; const aUser: string): Boolean;
function Unshelve(const aTag: string): Boolean;
function Unshelve(const aTag, aUser: string): Boolean;
function Suppress(const aTag: string): Boolean;
function Suppress(const aTag, aUser: string): Boolean;
function Unsuppress(const aTag: string): Boolean;
function Unsuppress(const aTag, aUser: string): Boolean;
function CheckExpiry: Integer;
procedure RemoveAll;
procedure BeginUpdate;
procedure EndUpdate;
function Count: Integer;
function Find(const aTag: string): TsgcGridAlarm;
function IndexOf(const aTag: string): Integer;
function Matches(aAlarm: TsgcGridAlarm): Boolean;
function UnackCount: Integer;
function HighestUnackPriority: Integer;
function GetTime: TDateTime;
procedure AddListener(aEvent: TsgcGridAlarmListenerEvent);
procedure RemoveListener(aEvent: TsgcGridAlarmListenerEvent);
function SaveToJSON(aFilteredOnly: Boolean = False): string;
procedure SaveToJSONFile(const aFileName: string; aFilteredOnly: Boolean = False);
function SaveToCSV(aFilteredOnly: Boolean = False; aDelimiter: Char = ','): string;
procedure SaveToCSVFile(const aFileName: string; aFilteredOnly: Boolean = False; aDelimiter: Char = ',');
```


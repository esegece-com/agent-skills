# TsgcPlannerGoogleSyncState

kind: class
unit: sgcPlannerWS_Google

## Properties

| Delphi | Type |
| --- | --- |
| `CalendarId: string` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcPlannerGoogleStateItem (read-only)` | [TsgcPlannerGoogleStateItem](./TsgcPlannerGoogleStateItem.md) |
| `SyncToken: string` | `string` |
| `TimeZone: string` | `string` |

## Methods

```pascal
procedure Clear;
function Add(const aLocalId: string): TsgcPlannerGoogleStateItem;
function FindByLocalId(const aLocalId: string): TsgcPlannerGoogleStateItem;
function FindByEventId(const aEventId: string): TsgcPlannerGoogleStateItem;
function Remove(const aLocalId: string): Boolean;
function ResolveLocalId(const aEventId, aPlannerId: string): string;
function ToJSON: string;
function FromJSON(const aJSON: string): Boolean;
procedure SaveToStream(aStream: TStream);
function LoadFromStream(aStream: TStream): Boolean;
procedure SaveToFile(const aFileName: string);
function LoadFromFile(const aFileName: string): Boolean;
```


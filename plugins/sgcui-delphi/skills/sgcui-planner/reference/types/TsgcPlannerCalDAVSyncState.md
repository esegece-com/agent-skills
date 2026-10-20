# TsgcPlannerCalDAVSyncState

kind: class
unit: sgcPlannerWS_CalDAV

## Properties

| Delphi | Type |
| --- | --- |
| `CalendarURL: string` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcPlannerCalDAVStateItem (read-only)` | [TsgcPlannerCalDAVStateItem](./TsgcPlannerCalDAVStateItem.md) |
| `SyncToken: string` | `string` |

## Methods

```pascal
procedure Clear;
function Add(const aLocalId: string): TsgcPlannerCalDAVStateItem;
function FindByLocalId(const aLocalId: string): TsgcPlannerCalDAVStateItem;
function FindByHref(const aHref: string): TsgcPlannerCalDAVStateItem;
function Remove(const aLocalId: string): Boolean;
function ToJSON: string;
function FromJSON(const aJSON: string): Boolean;
procedure SaveToStream(aStream: TStream);
function LoadFromStream(aStream: TStream): Boolean;
procedure SaveToFile(const aFileName: string);
function LoadFromFile(const aFileName: string): Boolean;
```


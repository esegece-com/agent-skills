# TsgcGoogleCalendarEventList

kind: class
unit: sgcHTTP_Google_Calendar

## Properties

| Delphi | Type |
| --- | --- |
| `Event[Index: Integer]: TsgcGoogleCalendarEventItem (read-only)` | `TsgcGoogleCalendarEventItem` |
| `NextSyncToken: string` | `string` |
| `Item[Index: Integer]: TsgcQueueItemBase (read-only)` | `TsgcQueueItemBase` |
| `Count: Integer (read-only)` | `Integer` |
| `OwnObjects: Boolean` | `Boolean` |
| `Duplicates: TDuplicates` | `TDuplicates` |
| `IsEmpty: Boolean (read-only)` | `Boolean` |
| `ListType: TsgcThreadListType` | `TsgcThreadListType` |

## Methods

```pascal
procedure AddEvent(const aEvent: TsgcGoogleCalendarEventItem);
function GetEvent(const aId: string): TsgcGoogleCalendarEventItem;
procedure SortByOrder(aAscending: Boolean = True);
procedure AddItem(const aItem: TsgcQueueItemBase);
function DeleteItem(const aID: String): Boolean;
function DeleteItem(const Index: Integer): Boolean;
function GetItem(const aID: String): TsgcQueueItemBase;
function GetItem(const Index: Integer): TsgcQueueItemBase;
procedure Clear;
procedure Add(Item: Pointer);
procedure AddKey(Item: Pointer; const aKey: String);
procedure Delete(Index: Integer);
procedure DeleteKey(Index: Integer; const aKey: String);
function GetValue(const aKey: String): TObject;
function LockList: TList;
procedure Remove(Item: Pointer);
procedure RemoveItem(Item: Pointer; Direction: TList.TDirection);
procedure UnlockList;
```


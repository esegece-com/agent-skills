# TsgcE2EE_Users

kind: class
unit: sgcE2EE_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Item[Index: Integer]: TsgcQueueItemBase (read-only)` | `TsgcQueueItemBase` |
| `Count: Integer (read-only)` | `Integer` |
| `OwnObjects: Boolean` | `Boolean` |
| `Duplicates: TDuplicates` | `TDuplicates` |
| `IsEmpty: Boolean (read-only)` | `Boolean` |
| `ListType: TsgcThreadListType` | `TsgcThreadListType` |

## Methods

```pascal
function AddUser(const aUserId, aPublicKey: string; const aConnection: TsgcWSConnection = nil): TsgcE2EE_User;
function GetUser(const aUserId: string): TsgcE2EE_User;
function GetUser(const aConnection: TsgcWSConnection): TsgcE2EE_User;
function RemoveUser(const aUserId: string): Boolean;
function RemoveUser(const aConnection: TsgcWSConnection): Boolean;
function AsJSONList: string;
procedure ReadJSONList(const aValue: string);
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


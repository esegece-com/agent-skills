# TsgcAI_MCP_Prompt_Arguments

kind: class
unit: sgcAI_MCP_Classes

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
procedure AddArgument(aArgument: TsgcAI_MCP_Prompt_Argument);
procedure AddArgument(const aName, aDescription: string; aRequired: Boolean);
function RemoveArgument(const aName: string): Boolean;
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


# TsgcRichLists

kind: class
unit: sgcRichEdit_Styles

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcRichList (read-only)` | `TsgcRichList` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure Clear;
function Add(aId: Integer = 0): TsgcRichList;
function AddBullets: TsgcRichList;
function AddNumbers: TsgcRichList;
procedure Delete(aIndex: Integer);
function IndexOf(aId: Integer): Integer;
function Find(aId: Integer): TsgcRichList;
```


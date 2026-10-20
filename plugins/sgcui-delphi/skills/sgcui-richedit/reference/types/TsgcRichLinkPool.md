# TsgcRichLinkPool

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `HighId: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aURL: TsgcRichString; const aTitle: TsgcRichString = ''; const aTarget: string = ''): Integer;
function Get(aId: Integer): TsgcRichLink;
procedure Clear;
function IsValid(aId: Integer): Boolean;
procedure CheckId(aId: Integer);
procedure AddRef(aId: Integer);
procedure Release(aId: Integer);
function RefCount(aId: Integer): Integer;
function Purge: Integer;
```


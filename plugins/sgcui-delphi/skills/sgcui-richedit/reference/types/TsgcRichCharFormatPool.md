# TsgcRichCharFormatPool

kind: class
unit: sgcRichEdit_Styles

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `HighId: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Intern(const aFormat: TsgcRichCharFormat): Integer;
function Get(aId: Integer): TsgcRichCharFormat;
procedure Clear;
function IsValid(aId: Integer): Boolean;
procedure CheckId(aId: Integer);
procedure AddRef(aId: Integer);
procedure Release(aId: Integer);
function RefCount(aId: Integer): Integer;
function Purge: Integer;
```


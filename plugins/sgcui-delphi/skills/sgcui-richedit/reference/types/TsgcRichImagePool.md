# TsgcRichImagePool

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `HighId: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Add(const aMime: string; const aData: TsgcRichBytes; aPixelWidth, aPixelHeight: Integer): Integer;
function Get(aId: Integer): TsgcRichImage;
procedure Clear;
function IsValid(aId: Integer): Boolean;
procedure CheckId(aId: Integer);
procedure AddRef(aId: Integer);
procedure Release(aId: Integer);
function RefCount(aId: Integer): Integer;
function Purge: Integer;
```


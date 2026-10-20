# TsgcRichStyleSheet

kind: class
unit: sgcRichEdit_Styles

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcRichStyle (read-only)` | `TsgcRichStyle` |
| `Version: Integer (read-only)` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
function Add(const aName: TsgcRichString; aKind: TsgcRichStyleKind) : TsgcRichStyle;
procedure Delete(aIndex: Integer);
function IndexOf(const aName: TsgcRichString): Integer;
function Find(const aName: TsgcRichString): TsgcRichStyle;
procedure Rename(aStyle: TsgcRichStyle; const aNewName: TsgcRichString);
procedure AddBuiltIns;
function ResolveParaFormat(const aStyle: TsgcRichString; aDirection: TsgcRichDirection = rdiLTR): TsgcRichParaFormat;
function ResolveCharFormat(const aParaStyle: TsgcRichString; const aDirect: TsgcRichCharFormat): TsgcRichCharFormat;
function ResolveTableBorders(const aStyle: TsgcRichString) : TsgcRichTableBorders;
```


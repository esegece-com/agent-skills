# TsgcKeyboardLayout

kind: class
unit: sgcEditors_Keyboard

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string (read-only)` | `string` |
| `DisplayName: TsgcKeyboardText` | `TsgcKeyboardText` |
| `DeadKeys: TsgcKeyboardText (read-only)` | `TsgcKeyboardText` |

## Methods

```pascal
procedure SetRows(const aRows: array of string; const aDeadKeys: string);
function KeyCount(aRow: Integer): Integer;
function KeyOutput(aRow, aIndex: Integer; aLevel: TsgcKeyboardLevel): TsgcKeyboardText;
function IsDeadKey(const aText: TsgcKeyboardText): Boolean;
function HasAltGr: Boolean;
```


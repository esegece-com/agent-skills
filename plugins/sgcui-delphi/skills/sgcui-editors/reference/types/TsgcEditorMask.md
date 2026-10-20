# TsgcEditorMask

kind: class
unit: sgcEditors_Mask

## Properties

| Delphi | Type |
| --- | --- |
| `BlankChar: Char` | `Char` |
| `SaveLiterals: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SetMask(const aMask: string; aSyntax: TsgcEditorMaskSyntax; const aSettings: TFormatSettings);
function Active: Boolean;
function PositionCount: Integer;
function IsLiteral(aPos: Integer): Boolean;
function IsRequired(aPos: Integer): Boolean;
function EditText: string;
function GetText: string;
procedure SetText(const aValue: string);
function InsertChar(var aPos: Integer; aChar: Char): Boolean;
function DeleteBack(var aPos: Integer): Boolean;
function DeleteForward(var aPos: Integer): Boolean;
procedure DeleteRange(aStart, aLength: Integer);
function Paste(var aPos: Integer; const aText: string): Integer;
function FirstInputPos: Integer;
function LastInputPos: Integer;
function NextInputPos(aPos: Integer): Integer;
function PrevInputPos(aPos: Integer): Integer;
function IsComplete: Boolean;
function IsEmpty: Boolean;
procedure Clear;
```


# TsgcCodeBuffer

kind: class
unit: sgcRichEdit_Code_Buffer

## Properties

| Delphi | Type |
| --- | --- |
| `Lines[aIndex: Integer]: TsgcCodeString` | `TsgcCodeString` |
| `Encoding: TsgcCodeEncoding` | `TsgcCodeEncoding` |
| `LineEnding: TsgcCodeLineEnding` | `TsgcCodeLineEnding` |
| `Undo: TsgcCodeUndo (read-only)` | `TsgcCodeUndo` |
| `Version: Cardinal (read-only)` | `Cardinal` |
| `Modified: Boolean (read-only)` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnLinesChange: TsgcCodeLinesChangeEvent` | `TsgcCodeLinesChangeEvent` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Clear;
function Count: Integer;
function LineLength(aIndex: Integer): Integer;
function LineData(aIndex: Integer): PsgcCodeLine;
function GetText: TsgcCodeString;
procedure SetText(const aText: TsgcCodeString);
function GetRangeText(const aRange: TsgcCodeRange): TsgcCodeString;
function Replace(const aRange: TsgcCodeRange; const aText: TsgcCodeString): TsgcCodePos;
procedure ReplaceLineTexts(const aIndexes: TsgcCodeIntArray; const aTexts: TsgcCodeStringArray);
function ClampPos(const aPos: TsgcCodePos): TsgcCodePos;
function TextLength: Integer;
function PosToOffset(const aPos: TsgcCodePos): Integer;
function OffsetToPos(aOffset: Integer): TsgcCodePos;
procedure LoadFromStream(aStream: TStream);
procedure LoadFromFile(const aFileName: string);
procedure SaveToStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure SetSavePoint;
procedure BeginUpdate;
procedure EndUpdate;
```


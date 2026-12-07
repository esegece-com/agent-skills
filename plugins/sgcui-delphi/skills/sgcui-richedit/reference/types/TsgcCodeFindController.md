# TsgcCodeFindController

kind: class
unit: sgcRichEdit_Code_Editor

## Properties

| Delphi | Type |
| --- | --- |
| `Mode: TsgcCodeFindBarMode (read-only)` | `TsgcCodeFindBarMode` |
| `Editor: TsgcCodeEditController (read-only)` | `TsgcCodeEditController` |
| `Visible: Boolean (read-only)` | `Boolean` |
| `FindText: TsgcCodeString` | `TsgcCodeString` |
| `ReplaceText: TsgcCodeString` | `TsgcCodeString` |
| `Options: TsgcCodeFindOptions` | `TsgcCodeFindOptions` |
| `History: TStrings (read-only)` | `TStrings` |
| `MatchIndex: Integer (read-only)` | `Integer` |
| `MatchCount: Integer (read-only)` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function StatusText: string;
procedure Show(aMode: TsgcCodeFindBarMode);
procedure Close;
function FindNext: Boolean;
function FindPrevious: Boolean;
function ReplaceCurrent: Boolean;
function ReplaceAll: Integer;
function GoToLine(const aText: string): Boolean;
function Tick(aNowMs: Cardinal): Boolean;
```


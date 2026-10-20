# TsgcRichEditCommandSource

kind: class
unit: sgcRichEdit_Commands

## Properties

| Delphi | Type |
| --- | --- |
| `Commands: TsgcRichEditCommands (read-only)` | `TsgcRichEditCommands` |

## Methods

```pascal
function CommandOf(aIndex: Integer; out aCommand: TsgcRichEditCommand): Boolean;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
```


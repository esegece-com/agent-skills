# TsgcCodeEditCommandSource

kind: class
unit: sgcRichEdit_Code_Commands

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcCodeEditController (read-only)` | [TsgcCodeEditController](./TsgcCodeEditController.md) |

## Methods

```pascal
function CommandOf(aIndex: Integer; out aCommand: TsgcCodeCommand): Boolean;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
```


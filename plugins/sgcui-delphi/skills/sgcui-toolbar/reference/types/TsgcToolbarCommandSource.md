# TsgcToolbarCommandSource

kind: class
unit: sgcToolbar_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcToolbarModel (read-only)` | `TsgcToolbarModel` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExecuteItem: TsgcToolbarItemIndexProc` | `TsgcToolbarItemIndexProc` |
| `OnGetShortCut: TsgcToolbarItemTextFunc` | `TsgcToolbarItemTextFunc` |

## Methods

```pascal
function IsCommandItem(aItem: TsgcToolbarItem): Boolean;
function ItemIndexOf(aIndex: Integer): Integer;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
```


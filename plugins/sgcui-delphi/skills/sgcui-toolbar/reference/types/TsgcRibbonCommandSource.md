# TsgcRibbonCommandSource

kind: class
unit: sgcToolbar_Ribbon_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcRibbonModel (read-only)` | `TsgcRibbonModel` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExecuteItem: TsgcRibbonItemProc` | `TsgcRibbonItemProc` |
| `OnSelectGalleryItem: TsgcRibbonGalleryItemProc` | `TsgcRibbonGalleryItemProc` |
| `OnExecuteBackstageCommand: TsgcRibbonBackstageCommandProc` | `TsgcRibbonBackstageCommandProc` |
| `OnGetShortCut: TsgcRibbonItemTextFunc` | `TsgcRibbonItemTextFunc` |

## Methods

```pascal
function IsCommandItem(aItem: TsgcRibbonItem): Boolean;
function FindCommand(aIndex: Integer; out aRef: TsgcRibbonCommandRef): Boolean;
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
```


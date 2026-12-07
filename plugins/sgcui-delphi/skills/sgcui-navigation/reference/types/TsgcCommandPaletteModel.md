# TsgcCommandPaletteModel

kind: class
unit: sgcNavigation_Palette

## Overview

**Unit:** sgcNavigation_Palette

**TsgcCommandPaletteModel** is the framework neutral command palette: the own commands, the sources, the recently used list, the query and the scored results. **TsgcCommandPaletteController** in the same unit maps the keys and the mouse to the model. The VCL, FireMonkey, WinForms, WPF and Avalonia palettes own one model each. The whole unit is part of the Registered edition (SGC_NAVIGATION_ADVANCED). The model is used from the main thread.

### Results

**Refresh** calls UpdateCommands of every source and builds the results:

- An empty Query lists the "Recently used" section, the ids of Recent that still exist, most recent first, and then every other command grouped by category. The categories keep the order in which they first appear: the own commands first, then the sources in collection order.
- A Query ranks the commands with sgcFuzzyMatch over the Caption. When the caption does not match, Keywords, Category and Path are tried with a quarter of the score and no highlight. The list is sorted by score, then by caption.
- OnFilter can change the score of every command or hide it.
- Hidden commands are never listed, disabled ones only with ShowDisabled.
- Section headers (ShowCategory) are rows that cannot be selected.
- MaxResults (100 by default) caps the number of command rows.

### Controller

**TsgcCommandPaletteController**.Create(aModel, aHost) takes an IsgcCommandPaletteHost (Invalidate, Close, NotifyAcc). QueryChanged(aQuery) sets the query. KeyDown(aKey, aShift) moves the selection with Up and Down (wrapping), PgUp, PgDn, Home and End, executes the selected command with Enter and asks the host to close with Enter and Escape. MouseMove, MouseDown, MouseUp and MouseWheel handle the pointer.

### Example

```pascal
uses
  SysUtils, sgcUICore_Commands, sgcNavigation_Palette;

procedure TestPalette;
var
  oModel: TsgcCommandPaletteModel;
  i: Integer;
begin
  oModel := TsgcCommandPaletteModel.Create;
  try
    oModel.Commands.AddCommand('Open file', 'File', 'Ctrl+O');
    oModel.Commands.AddCommand('Save all', 'File', 'Ctrl+Shift+S');
    oModel.Commands.AddCommand('Toggle sidebar', 'View');
    oModel.Query := 'sv';
    for i := 0 to oModel.ResultCount - 1 do
      if oModel.Results[i].Kind = cprCommand then
        WriteLn(oModel.Results[i].Caption, ' ', oModel.Results[i].Score);
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Results[Index: Integer]: TsgcCommandPaletteResult (read-only)` | [TsgcCommandPaletteResult](./TsgcCommandPaletteResult.md) | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `ResultCount: Integer (read-only)` | `Integer` | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `CommandCount: Integer (read-only)` | `Integer` | The rows, headers included, and the number of command rows. A TsgcCommandPaletteResult has Kind (cprCommand or cprHeader), Caption, Info (the TsgcUICommandInfo), ImageIndex, SourceIndex (-1 for an own command), CommandIndex, Score and MatchPositions. |
| `ItemIndex: Integer` | `Integer` | The selected row (never a header), the first row shown and the row under the pointer. |
| `HotIndex: Integer (read-only)` | `Integer` | The selected row (never a header), the first row shown and the row under the pointer. |
| `TopIndex: Integer` | `Integer` | The selected row (never a header), the first row shown and the row under the pointer. |
| `Query: string` | `string` | The text typed by the user. Setting it calls Refresh. |
| `LayoutWidth: Integer (read-only)` | `Integer` |  |
| `LayoutHeight: Integer (read-only)` | `Integer` |  |
| `LayoutScale: Double (read-only)` | `Double` |  |
| `Commands: TsgcCommandPaletteCommands` | [TsgcCommandPaletteCommands](./TsgcCommandPaletteCommands.md) | Published, see TsgcVCLCommandPalette. |
| `Sources: TsgcCommandPaletteSources` | [TsgcCommandPaletteSources](./TsgcCommandPaletteSources.md) | Published, see TsgcVCLCommandPalette. |
| `Recent: TStrings` | `TStrings` | Published, see TsgcVCLCommandPalette. |
| `MaxRecent: Integer` | `Integer` | Published, see TsgcVCLCommandPalette. |
| `ShowDisabled: Boolean` | `Boolean` | Published, see TsgcVCLCommandPalette. |
| `ShowCategory: Boolean` | `Boolean` | Published, see TsgcVCLCommandPalette. |
| `ShowIcons: Boolean` | `Boolean` | Published, see TsgcVCLCommandPalette. |
| `Placeholder: string` | `string` | Published, see TsgcVCLCommandPalette. |
| `MaxResults: Integer` | `Integer` | The maximum number of command rows, 100 by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Published, see TsgcVCLCommandPalette. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | Published, see TsgcVCLCommandPalette. |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnExecute: TsgcCommandPaletteExecuteEvent` | [TsgcCommandPaletteExecuteEvent](./TsgcCommandPaletteExecuteEvent.md) |
| `OnFilter: TsgcCommandPaletteFilterEvent` | [TsgcCommandPaletteFilterEvent](./TsgcCommandPaletteFilterEvent.md) |
| `OnShow: TNotifyEvent` | `TNotifyEvent` |
| `OnClose: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure Refresh;
function Execute(aResultIndex: Integer): Boolean;
procedure AddRecent(const aId: string);
function SaveRecent: string;
function LoadRecent(const aJSON: string): Boolean;
function GetSourceImage(aResultIndex: Integer; out aImage: TsgcUIImage): Boolean;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
function HitTest(aX, aY: Double): Integer;
function RowHeight(aIndex: Integer; aScale: Double = 1): Double;
function IsSelectable(aIndex: Integer): Boolean;
function NextSelectable(aIndex: Integer): Integer;
function PrevSelectable(aIndex: Integer): Integer;
function FirstSelectable: Integer;
function LastSelectable: Integer;
function PageRows: Integer;
function MaxTopIndex: Integer;
function EnsureVisible(aIndex: Integer): Boolean;
function ScrollBy(aRows: Integer): Boolean;
procedure SetHot(aIndex: Integer);
function GetAccent: TsgcUIColor;
procedure DoShow;
procedure DoClose;
```

| Methods | Description |
| --- | --- |
| `Refresh` | Rebuilds the results. ItemIndex goes to the first command and TopIndex to 0. |
| `Execute` | Runs a command: the own OnExecute, else its Action (Command in .NET), else the ExecuteCommand of the source. Then records the Id in Recent and fires OnExecute. False when the row is not an enabled command or the source refused. |
| `AddRecent` | Moves an id to the front of Recent, keeping at most MaxRecent ids. |
| `SaveRecent` | Recent as JSON: an object with the array "recent" of the ids. |
| `LoadRecent` | Recent as JSON: an object with the array "recent" of the ids. |
| `Layout` | The rows of a list in device pixels from TopIndex, and the row under a point. |
| `HitTest` | The rows of a list in device pixels from TopIndex, and the row under a point. |
| `NextSelectable` | Keyboard navigation over the command rows and scrolling. |
| `PrevSelectable` | Keyboard navigation over the command rows and scrolling. |
| `FirstSelectable` | Keyboard navigation over the command rows and scrolling. |
| `LastSelectable` | Keyboard navigation over the command rows and scrolling. |
| `PageRows` | Keyboard navigation over the command rows and scrolling. |
| `EnsureVisible` | Keyboard navigation over the command rows and scrolling. |
| `ScrollBy` | Keyboard navigation over the command rows and scrolling. |

## Method details

### Refresh

Rebuilds the results. ItemIndex goes to the first command and TopIndex to 0.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### Execute

Runs a command: the own OnExecute, else its Action (Command in .NET), else the ExecuteCommand of the source. Then records the Id in Recent and fires OnExecute. False when the row is not an enabled command or the source refused.

```pascal
function Execute(aResultIndex: Integer): Boolean;
```

```cpp
bool __fastcall Execute(int aResultIndex);
```

### AddRecent

Moves an id to the front of Recent, keeping at most MaxRecent ids.

```pascal
procedure AddRecent(const aId: string);
```

```cpp
void __fastcall AddRecent(const UnicodeString aId);
```

### SaveRecent

Recent as JSON: an object with the array "recent" of the ids.

```pascal
function SaveRecent: string;
```

```cpp
UnicodeString __fastcall SaveRecent();
```

### LoadRecent

Recent as JSON: an object with the array "recent" of the ids.

```pascal
function LoadRecent(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadRecent(const UnicodeString aJSON);
```

### Layout

The rows of a list in device pixels from TopIndex, and the row under a point.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1; aCanvas: TsgcUICanvas = nil);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale = 1, TsgcUICanvas * aCanvas = nil);
```

### HitTest

The rows of a list in device pixels from TopIndex, and the row under a point.

```pascal
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY);
```

### NextSelectable

Keyboard navigation over the command rows and scrolling.

```pascal
function NextSelectable(aIndex: Integer): Integer;
```

```cpp
int __fastcall NextSelectable(int aIndex);
```

### PrevSelectable

Keyboard navigation over the command rows and scrolling.

```pascal
function PrevSelectable(aIndex: Integer): Integer;
```

```cpp
int __fastcall PrevSelectable(int aIndex);
```

### FirstSelectable

Keyboard navigation over the command rows and scrolling.

```pascal
function FirstSelectable: Integer;
```

```cpp
int __fastcall FirstSelectable();
```

### LastSelectable

Keyboard navigation over the command rows and scrolling.

```pascal
function LastSelectable: Integer;
```

```cpp
int __fastcall LastSelectable();
```

### PageRows

Keyboard navigation over the command rows and scrolling.

```pascal
function PageRows: Integer;
```

```cpp
int __fastcall PageRows();
```

### EnsureVisible

Keyboard navigation over the command rows and scrolling.

```pascal
function EnsureVisible(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall EnsureVisible(int aIndex);
```

### ScrollBy

Keyboard navigation over the command rows and scrolling.

```pascal
function ScrollBy(aRows: Integer): Boolean;
```

```cpp
bool __fastcall ScrollBy(int aRows);
```


# TsgcVCLCommandPalette

unit: sgcNavigation_Palette_VCL

Add `sgcNavigation_Palette_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Palette_VCL

**TsgcVCLCommandPalette** is a non visual VCL component that owns a TsgcCommandPaletteModel and shows it in a popup tool window at the top centre of its owner form: a native edit for the query over a painted list of results. The commands come from its own **Commands** and from every component of **Sources** that supports IsgcUICommandSource, such as a navigation bar, a ribbon, a toolbar or a TsgcVCLActionListCommandSource. The palette is part of the Registered edition and is on the **SGC Navigation** palette page. See Command palette and Command sources.

### Shortcut and focus

The component chains the WindowProc of its owner form, the first TCustomForm of the Owner chain, and catches CM_CHILDKEY, sent to the parents of the focused control on every Delphi version from 7, and WM_KEYDOWN when the form itself has the focus. The hook follows the rule of the ribbon hook: released while another hook is chained after it, it stays inert, so a palette and a ribbon can be created and freed in any order. The popup closes on Esc, on Enter after the command ran, on a click on a command and on a click outside, and the focus saved by Show is restored, except after a click outside, which owns the focus.

### Example

```pascal
uses
  Classes, Controls, ActnList,
  sgcUICore_Commands, sgcNavigation_Palette, sgcNavigation_Palette_VCL;

procedure TfrmMain.CreatePalette;
var
  oActions: TsgcVCLActionListCommandSource;
begin
  FPalette := TsgcVCLCommandPalette.Create(Self);
  FPalette.Commands.AddCommand('New order', 'Orders', 'Ctrl+N').OnExecute :=
    OnNewOrder;
  FPalette.Commands.AddCommand('Toggle theme', 'View').OnExecute :=
    OnToggleTheme;

  // the items of the navigation bar and the actions of a TActionList
  FPalette.Sources.AddSource(FNav);
  oActions := TsgcVCLActionListCommandSource.Create(Self);
  oActions.ActionList := ActionList1;
  FPalette.Sources.AddSource(oActions);

  FPalette.OnExecute := OnPaletteExecute;
end;

procedure TfrmMain.OnPaletteExecute(Sender: TObject;
  const aInfo: TsgcUICommandInfo);
begin
  StatusBar1.SimpleText := aInfo.Caption;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Visible: Boolean (read-only)` | `Boolean` | `__property bool Visible /* read-only */;` | Public, read only. The popup is shown. |
| `Model: TsgcCommandPaletteModel (read-only)` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) | `__property TsgcCommandPaletteModel * Model /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Controller: TsgcCommandPaletteController (read-only)` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) | `__property TsgcCommandPaletteController * Controller /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Popup: TsgcVCLCommandPalettePopup (read-only)` | [TsgcVCLCommandPalettePopup](../types/TsgcVCLCommandPalettePopup.md) | `__property TsgcVCLCommandPalettePopup * Popup /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Recent: TStrings` | `TStrings` | `__property TStrings * Recent;` | Public. The ids of the last executed commands, most recent first. |
| `Commands: TsgcCommandPaletteCommands` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) | `__property TsgcCommandPaletteCommands * Commands;` | The own commands of the palette, a collection of TsgcCommandPaletteCommand: Caption, Category, Keywords, ShortCutText, ImageIndex, Hint, Enabled, Visible, Name (the stable id), Action and OnExecute. Commands.AddCommand(aCaption, aCategory, aShortCutText) adds one and returns it. |
| `Sources: TsgcCommandPaletteSources` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) | `__property TsgcCommandPaletteSources * Sources;` | The components that add their commands, a collection with one **Source** per item. Sources.AddSource(aComponent) adds one. A freed source is cleared from its item. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the own commands. The commands of a source use its GetCommandImage. |
| `MaxRecent: Integer` | `Integer` | `__property int MaxRecent;` | The number of recently used commands kept, 8 by default. |
| `ShowDisabled: Boolean` | `Boolean` | `__property bool ShowDisabled;` | Lists the disabled commands too, default False. |
| `ShowCategory: Boolean` | `Boolean` | `__property bool ShowCategory;` | Shows the section headers and the muted category or path of the rows, default True. |
| `ShowIcons: Boolean` | `Boolean` | `__property bool ShowIcons;` | Reserves the icon slot of the rows, default True. |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` | The cue text of the empty query, 'Type a command' by default. |
| `ShortCut: TShortCut` | `TShortCut` | `__property TShortCut ShortCut;` | The shortcut that opens the palette, Ctrl+Shift+P by default. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | The shortcut opens the palette, default True. |
| `Width: Integer` | `Integer` | `__property int Width;` | The width of the popup in logical pixels, 600 by default, multiplied by the PPI of the form / 96. A narrower form aligns the popup to its left edge, or to the right edge in right to left. |
| `MaxVisibleRows: Integer` | `Integer` | `__property int MaxVisibleRows;` | The rows shown before the list scrolls, 10 by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the popup. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the popup. AccentColor 0 (default) uses the accent of the theme. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnExecute: TsgcCommandPaletteExecuteEvent` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) | `__property TsgcCommandPaletteExecuteEvent OnExecute;` | A command ran, after its own OnExecute, its Action or the ExecuteCommand of its source. |
| `OnFilter: TsgcCommandPaletteFilterEvent` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) | `__property TsgcCommandPaletteFilterEvent OnFilter;` | Custom scoring: change aScore, or set aAccept to False to hide the command. |
| `OnShow: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShow;` | The palette opened or closed. |
| `OnClose: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClose;` | The palette opened or closed. |

## Methods

Delphi

```pascal
procedure Show;
procedure Close;
function HandleFormKey(var Key: Word; Shift: TShiftState): Boolean;
function SaveRecent: string;
function LoadRecent(const aJSON: string): Boolean;
```

C++Builder

```cpp
void __fastcall Show();
void __fastcall Close();
bool __fastcall HandleFormKey(unsigned short &Key, TShiftState Shift);
UnicodeString __fastcall SaveRecent();
bool __fastcall LoadRecent(const UnicodeString aJSON);
```

| Methods | Description |
| --- | --- |
| `Show` | Opens the palette with an empty query. |
| `Close` | Closes the palette and gives the focus back to the control that had it. |
| `SaveRecent` | Recent as JSON, an object with the array "recent" of the ids. |
| `LoadRecent` | Replaces Recent, False when the text is not valid. |

## Method details

### Show

Opens the palette with an empty query.

```pascal
procedure Show;
```

```cpp
void __fastcall Show();
```

### Close

Closes the palette and gives the focus back to the control that had it.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

### SaveRecent

Recent as JSON, an object with the array "recent" of the ids.

```pascal
function SaveRecent: string;
```

```cpp
UnicodeString __fastcall SaveRecent();
```

### LoadRecent

Replaces Recent, False when the text is not valid.

```pascal
function LoadRecent(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadRecent(const UnicodeString aJSON);
```


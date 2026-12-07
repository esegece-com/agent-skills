# TsgcFMXCommandPalette

unit: sgcNavigation_Palette_FMX

Add `sgcNavigation_Palette_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Palette_FMX

**TsgcFMXCommandPalette** is the FireMonkey command palette, from Delphi XE6 on, part of the Registered edition. It has the properties, methods and events of TsgcVCLCommandPalette on the same TsgcCommandPaletteModel. **TsgcFMXActionListCommandSource** exposes the actions of a FireMonkey TCustomActionList, and TsgcFMXNavigationBar, TsgcFMXRibbon and TsgcFMXToolbar are sources themselves.

### Differences from the VCL palette

- **Show** places an overlay aligned to the client area of the owner form, holding a panel at the top centre: a TEdit (Placeholder is its TextPrompt) over the painted list. The focus stays in the form, so the accessibility root of the form reaches the list on every platform. **Width** is in logical units.
- The overlay closes on Esc, on Enter after the command ran, on a click on a command, on a click outside the panel, when the form is deactivated and on Close.
- The **ShortCut** works on the desktop: the component chains the OnKeyDown and OnDeactivate events of its owner form through a hook owned by the form. A form whose OnKeyDown is assigned after the palette calls **HandleFormKey** first from its handler.
- On Android and iOS there is no shortcut: call Show, for example from a button or a long press.
- **Images** is a TCustomImageList of FMX.ImgList, Delphi XE8 or later.

### HandleFormKey

`function HandleFormKey(var Key: Word; var KeyChar: WideChar; Shift: TShiftState): Boolean;`

True when the key was the shortcut and the palette opened. Key and KeyChar are then cleared.

### Example

```pascal
uses
  System.Classes, System.UITypes, FMX.Forms, FMX.ActnList,
  sgcUICore_Commands, sgcNavigation_Palette, sgcNavigation_Palette_FMX;

procedure TfrmMain.CreatePalette;
var
  oActions: TsgcFMXActionListCommandSource;
begin
  FPalette := TsgcFMXCommandPalette.Create(Self);
  FPalette.Sources.AddSource(FNav);
  oActions := TsgcFMXActionListCommandSource.Create(Self);
  oActions.ActionList := ActionList1;
  FPalette.Sources.AddSource(oActions);
  // assigned after the palette, so it calls HandleFormKey first
  OnKeyDown := FormKeyDown;
end;

procedure TfrmMain.FormKeyDown(Sender: TObject; var Key: Word;
  var KeyChar: WideChar; Shift: TShiftState);
begin
  if FPalette.HandleFormKey(Key, KeyChar, Shift) then
    Exit;
  // the other keys of the form
end;

procedure TfrmMain.btnCommandsClick(Sender: TObject);
begin
  // Android and iOS have no shortcut
  FPalette.Show;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Visible: Boolean (read-only)` | `Boolean` | `__property bool Visible /* read-only */;` | Public, read only. The popup is shown. |
| `Model: TsgcCommandPaletteModel (read-only)` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) | `__property TsgcCommandPaletteModel * Model /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Controller: TsgcCommandPaletteController (read-only)` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) | `__property TsgcCommandPaletteController * Controller /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Popup: TsgcFMXCommandPalettePopup (read-only)` | [TsgcFMXCommandPalettePopup](../types/TsgcFMXCommandPalettePopup.md) | `__property TsgcFMXCommandPalettePopup * Popup /* read-only */;` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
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
function HandleFormKey(var Key: Word; var KeyChar: System.WideChar; Shift: TShiftState): Boolean;
function SaveRecent: string;
function LoadRecent(const aJSON: string): Boolean;
```

C++Builder

```cpp
void __fastcall Show();
void __fastcall Close();
bool __fastcall HandleFormKey(unsigned short &Key, System.WideChar &KeyChar, TShiftState Shift);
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


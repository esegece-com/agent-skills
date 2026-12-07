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

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Visible: Boolean (read-only)` | `Boolean` | `__property bool Visible /* read-only */;` |
| `Model: TsgcCommandPaletteModel (read-only)` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) | `__property TsgcCommandPaletteModel * Model /* read-only */;` |
| `Controller: TsgcCommandPaletteController (read-only)` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) | `__property TsgcCommandPaletteController * Controller /* read-only */;` |
| `Popup: TsgcFMXCommandPalettePopup (read-only)` | [TsgcFMXCommandPalettePopup](../types/TsgcFMXCommandPalettePopup.md) | `__property TsgcFMXCommandPalettePopup * Popup /* read-only */;` |
| `Recent: TStrings` | `TStrings` | `__property TStrings * Recent;` |
| `Commands: TsgcCommandPaletteCommands` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) | `__property TsgcCommandPaletteCommands * Commands;` |
| `Sources: TsgcCommandPaletteSources` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) | `__property TsgcCommandPaletteSources * Sources;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `MaxRecent: Integer` | `Integer` | `__property int MaxRecent;` |
| `ShowDisabled: Boolean` | `Boolean` | `__property bool ShowDisabled;` |
| `ShowCategory: Boolean` | `Boolean` | `__property bool ShowCategory;` |
| `ShowIcons: Boolean` | `Boolean` | `__property bool ShowIcons;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `ShortCut: TShortCut` | `TShortCut` | `__property TShortCut ShortCut;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `MaxVisibleRows: Integer` | `Integer` | `__property int MaxVisibleRows;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnExecute: TsgcCommandPaletteExecuteEvent` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) | `__property TsgcCommandPaletteExecuteEvent OnExecute;` |
| `OnFilter: TsgcCommandPaletteFilterEvent` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) | `__property TsgcCommandPaletteFilterEvent OnFilter;` |
| `OnShow: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShow;` |
| `OnClose: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClose;` |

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


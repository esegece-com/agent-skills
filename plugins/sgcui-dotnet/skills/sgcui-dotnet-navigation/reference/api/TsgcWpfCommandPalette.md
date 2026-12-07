# TsgcWpfCommandPalette

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLCommandPalette, TsgcFMXCommandPalette (unit sgcNavigation_Palette_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Palette_VCL

**TsgcVCLCommandPalette** is a non visual VCL component that owns a TsgcCommandPaletteModel and shows it in a popup tool window at the top centre of its owner form: a native edit for the query over a painted list of results. The commands come from its own **Commands** and from every component of **Sources** that supports IsgcUICommandSource, such as a navigation bar, a ribbon, a toolbar or a TsgcVCLActionListCommandSource. The palette is part of the Registered edition and is on the **SGC Navigation** palette page. See Command palette and Command sources.

### Shortcut and focus

The component chains the WindowProc of its owner form, the first TCustomForm of the Owner chain, and catches CM_CHILDKEY, sent to the parents of the focused control on every Delphi version from 7, and WM_KEYDOWN when the form itself has the focus. The hook follows the rule of the ribbon hook: released while another hook is chained after it, it stays inert, so a palette and a ribbon can be created and freed in any order. The popup closes on Esc, on Enter after the command ran, on a click on a command and on a click outside, and the focus saved by Show is restored, except after a click outside, which owns the focus.

### Example

```csharp
using System.Windows.Forms;
using esegece.sgcUICore;
using esegece.sgcNavigation;

public partial class MainForm : Form
{
    private TsgcWinFormsCommandPalette FPalette;

    private void CreatePalette(TsgcWinFormsNavigationBar aNav)
    {
        FPalette = new TsgcWinFormsCommandPalette();
        FPalette.OwnerForm = this;
        FPalette.Commands.AddCommand("New order", "Orders", "Ctrl+N").OnExecute =
            Sender => NewOrder();
        FPalette.Sources.AddSource(aNav);
        FPalette.OnExecute = (Sender, aInfo) => Text = aInfo.Caption;
    }

    private void NewOrder()
    {
    }
}
```

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfCommandPalette x:Name="WpfCommandPalette1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfCommandPalette` |
| `ActiveProperty` | `bool` | `TsgcWpfCommandPalette` |
| `MaxRecentProperty` | `int` | `TsgcWpfCommandPalette` |
| `MaxVisibleRowsProperty` | `int` | `TsgcWpfCommandPalette` |
| `OwnerWindowProperty` | `Window` | `TsgcWpfCommandPalette` |
| `PlaceholderProperty` | `string` | `TsgcWpfCommandPalette` |
| `PopupWidthProperty` | `int` | `TsgcWpfCommandPalette` |
| `ShowCategoryProperty` | `bool` | `TsgcWpfCommandPalette` |
| `ShowDisabledProperty` | `bool` | `TsgcWpfCommandPalette` |
| `ShowIconsProperty` | `bool` | `TsgcWpfCommandPalette` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfCommandPalette` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The theme of the popup. AccentColor 0 (default) uses the accent of the theme. |
| `bool Active { get; set; }` | `bool` | The shortcut opens the palette, default True. |
| `TsgcCommandPaletteCommands Commands { get; }` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) | The own commands of the palette, a collection of TsgcCommandPaletteCommand: Caption, Category, Keywords, ShortCutText, ImageIndex, Hint, Enabled, Visible, Name (the stable id), Action and OnExecute. Commands.AddCommand(aCaption, aCategory, aShortCutText) adds one and returns it. |
| `TsgcCommandPaletteController Controller { get; }` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Window EffectiveOwner { get; }` | `Window` | |
| `Window HookedWindow { get; }` | `Window` | |
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` | The image list of the ImageIndex of the own commands. The commands of a source use its GetCommandImage. |
| `bool IsOpen { get; }` | `bool` | |
| `int MaxRecent { get; set; }` | `int` | The number of recently used commands kept, 8 by default. |
| `int MaxVisibleRows { get; set; }` | `int` | The rows shown before the list scrolls, 10 by default. |
| `TsgcCommandPaletteModel Model { get; }` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The palette opened or closed. |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) | A command ran, after its own OnExecute, its Action or the ExecuteCommand of its source. |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) | Custom scoring: change aScore, or set aAccept to False to hide the command. |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The palette opened or closed. |
| `Window OwnerWindow { get; set; }` | `Window` | |
| `string Placeholder { get; set; }` | `string` | The cue text of the empty query, 'Type a command' by default. |
| `TsgcWpfCommandPalettePopup Popup { get; }` | `TsgcWpfCommandPalettePopup` | Public. The palette model, also usable for the headless PNG and SVG output, its controller, and the popup window (nil until the first Show). |
| `Rect PopupBounds { get; }` | `Rect` | |
| `int PopupWidth { get; set; }` | `int` | |
| `List<string> Recent { get; }` | `List<string>` | Public. The ids of the last executed commands, most recent first. |
| `KeyGesture ShortCut { get; set; }` | `KeyGesture` | The shortcut that opens the palette, Ctrl+Shift+P by default. |
| `bool ShowCategory { get; set; }` | `bool` | Shows the section headers and the muted category or path of the rows, default True. |
| `bool ShowDisabled { get; set; }` | `bool` | Lists the disabled commands too, default False. |
| `bool ShowIcons { get; set; }` | `bool` | Reserves the icon slot of the rows, default True. |
| `TsgcCommandPaletteSources Sources { get; }` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) | The components that add their commands, a collection with one **Source** per item. Sources.AddSource(aComponent) adds one. A freed source is cleared from its item. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the popup. AccentColor 0 (default) uses the accent of the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close()` | `void` | Closes the palette and gives the focus back to the control that had it. |
| `bool LoadRecent(string aJSON)` | `bool` | Replaces Recent, False when the text is not valid. |
| `string SaveRecent()` | `string` | Recent as JSON, an object with the array "recent" of the ids. |
| `void Show()` | `void` | Opens the palette with an empty query. |


# TsgcWinFormsCommandPalette

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.WinForms
host: WinForms
delphi: TsgcVCLCommandPalette, TsgcFMXCommandPalette (unit sgcNavigation_Palette_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool Active { get; set; }` | `bool` |
| `TsgcCommandPaletteCommands Commands { get; }` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) |
| `TsgcCommandPaletteController Controller { get; }` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) |
| `ImageList Images { get; set; }` | `ImageList` |
| `int MaxRecent { get; set; }` | `int` |
| `int MaxVisibleRows { get; set; }` | `int` |
| `TsgcCommandPaletteModel Model { get; }` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `Form OwnerForm { get; set; }` | `Form` |
| `string Placeholder { get; set; }` | `string` |
| `TsgcWinFormsCommandPalettePopup Popup { get; }` | `TsgcWinFormsCommandPalettePopup` |
| `List<string> Recent { get; }` | `List<string>` |
| `Keys ShortCut { get; set; }` | `Keys` |
| `bool ShowCategory { get; set; }` | `bool` |
| `bool ShowDisabled { get; set; }` | `bool` |
| `bool ShowIcons { get; set; }` | `bool` |
| `TsgcCommandPaletteSources Sources { get; }` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `bool Visible { get; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `bool LoadRecent(string aJSON)` | `bool` |
| `string SaveRecent()` | `string` |
| `void Show()` | `void` |


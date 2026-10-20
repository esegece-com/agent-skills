# TsgcAvaloniaCommandPalette

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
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
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `bool InOverlay { get; }` | `bool` |
| `int MaxRecent { get; set; }` | `int` |
| `int MaxVisibleRows { get; set; }` | `int` |
| `TsgcCommandPaletteModel Model { get; }` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TopLevel Owner { get; set; }` | `TopLevel` |
| `string Placeholder { get; set; }` | `string` |
| `TsgcAvaloniaCommandPalettePopup Popup { get; }` | `TsgcAvaloniaCommandPalettePopup` |
| `Rect PopupBounds { get; }` | `Rect` |
| `List<string> Recent { get; }` | `List<string>` |
| `KeyGesture ShortCut { get; set; }` | `KeyGesture` |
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
| `void Dispose()` | `void` |
| `bool LoadRecent(string aJSON)` | `bool` |
| `string SaveRecent()` | `string` |
| `void Show()` | `void` |


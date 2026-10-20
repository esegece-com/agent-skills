# TsgcWpfCommandPalette

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Wpf
host: Wpf
delphi: TsgcVCLCommandPalette, TsgcFMXCommandPalette (unit sgcNavigation_Palette_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool Active { get; set; }` | `bool` |
| `TsgcCommandPaletteCommands Commands { get; }` | [TsgcCommandPaletteCommands](../types/TsgcCommandPaletteCommands.md) |
| `TsgcCommandPaletteController Controller { get; }` | [TsgcCommandPaletteController](../types/TsgcCommandPaletteController.md) |
| `Window EffectiveOwner { get; }` | `Window` |
| `Window HookedWindow { get; }` | `Window` |
| `IList<ImageSource> Images { get; set; }` | `IList<ImageSource>` |
| `bool IsOpen { get; }` | `bool` |
| `int MaxRecent { get; set; }` | `int` |
| `int MaxVisibleRows { get; set; }` | `int` |
| `TsgcCommandPaletteModel Model { get; }` | [TsgcCommandPaletteModel](../types/TsgcCommandPaletteModel.md) |
| `TsgcUINotifyEvent OnClose { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCommandPaletteExecuteEvent OnExecute { get; set; }` | [TsgcCommandPaletteExecuteEvent](../types/TsgcCommandPaletteExecuteEvent.md) |
| `TsgcCommandPaletteFilterEvent OnFilter { get; set; }` | [TsgcCommandPaletteFilterEvent](../types/TsgcCommandPaletteFilterEvent.md) |
| `TsgcUINotifyEvent OnShow { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `Window OwnerWindow { get; set; }` | `Window` |
| `string Placeholder { get; set; }` | `string` |
| `TsgcWpfCommandPalettePopup Popup { get; }` | `TsgcWpfCommandPalettePopup` |
| `Rect PopupBounds { get; }` | `Rect` |
| `int PopupWidth { get; set; }` | `int` |
| `List<string> Recent { get; }` | `List<string>` |
| `KeyGesture ShortCut { get; set; }` | `KeyGesture` |
| `bool ShowCategory { get; set; }` | `bool` |
| `bool ShowDisabled { get; set; }` | `bool` |
| `bool ShowIcons { get; set; }` | `bool` |
| `TsgcCommandPaletteSources Sources { get; }` | [TsgcCommandPaletteSources](../types/TsgcCommandPaletteSources.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `bool LoadRecent(string aJSON)` | `bool` |
| `string SaveRecent()` | `string` |
| `void Show()` | `void` |


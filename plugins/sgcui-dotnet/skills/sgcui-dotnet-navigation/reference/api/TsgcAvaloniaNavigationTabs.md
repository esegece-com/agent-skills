# TsgcAvaloniaNavigationTabs

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLNavigationTabs, TsgcFMXNavigationTabs (unit sgcNavigation_Tabs_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNavigationTabs x:Name="AvaloniaNavigationTabs1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaNavigationTabs` |
| `ActiveIndexProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `CloseButtonsProperty` | `TsgcNavigationTabCloseButtons` | `TsgcAvaloniaNavigationTabs` |
| `HandleCloseShortcutsProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `ShowListButtonProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `ShowNewButtonProperty` | `bool` | `TsgcAvaloniaNavigationTabs` |
| `TabMaxWidthProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `TabMinWidthProperty` | `int` | `TsgcAvaloniaNavigationTabs` |
| `TabSizingProperty` | `TsgcNavigationTabSizing` | `TsgcAvaloniaNavigationTabs` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaNavigationTabs` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveIndex { get; set; }` | `int` |
| `TsgcNavigationTabCloseButtons CloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) |
| `TsgcNavigationTabsController Controller { get; }` | [TsgcNavigationTabsController](../types/TsgcNavigationTabsController.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool HandleCloseShortcuts { get; set; }` | `bool` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `ContextMenu ListMenu { get; }` | `ContextMenu` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcNavigationTabsModel Model { get; }` | [TsgcNavigationTabsModel](../types/TsgcNavigationTabsModel.md) |
| `TsgcUINotifyEvent OnNewTab { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnTabChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcNavigationTabCloseEvent OnTabClose { get; set; }` | [TsgcNavigationTabCloseEvent](../types/TsgcNavigationTabCloseEvent.md) |
| `TsgcNavigationTabMovedEvent OnTabMoved { get; set; }` | [TsgcNavigationTabMovedEvent](../types/TsgcNavigationTabMovedEvent.md) |
| `TsgcAvaloniaNavigationTabTearOffEvent OnTabTearOff { get; set; }` | [TsgcAvaloniaNavigationTabTearOffEvent](../types/TsgcAvaloniaNavigationTabTearOffEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowListButton { get; set; }` | `bool` |
| `bool ShowNewButton { get; set; }` | `bool` |
| `int TabMaxWidth { get; set; }` | `int` |
| `int TabMinWidth { get; set; }` | `int` |
| `TsgcNavigationTabSizing TabSizing { get; set; }` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) |
| `TsgcNavigationTabs Tabs { get; }` | [TsgcNavigationTabs](../types/TsgcNavigationTabs.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `bool LoadLayout(string aJSON)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |


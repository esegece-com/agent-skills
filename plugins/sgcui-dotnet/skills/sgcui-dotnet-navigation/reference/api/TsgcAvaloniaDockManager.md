# TsgcAvaloniaDockManager

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLDockManager, TsgcFMXDockManager (unit sgcNavigation_Dock_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDockManager x:Name="AvaloniaDockManager1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowFloating { get; set; }` | `bool` |
| `int AutoHideDelay { get; set; }` | `int` |
| `TsgcDockManagerController Controller { get; }` | [TsgcDockManagerController](../types/TsgcDockManagerController.md) |
| `TsgcNavigationTabCloseButtons DocumentCloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) |
| `bool DocumentShowListButton { get; set; }` | `bool` |
| `bool DocumentShowNewButton { get; set; }` | `bool` |
| `TsgcNavigationTabSizing DocumentTabSizing { get; set; }` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) |
| `uint FrameCount { get; }` | `uint` |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` |
| `int MaxFPS { get; set; }` | `int` |
| `int MinPanelSize { get; set; }` | `int` |
| `TsgcDockManagerModel Model { get; }` | [TsgcDockManagerModel](../types/TsgcDockManagerModel.md) |
| `TsgcUINotifyEvent OnActiveDocumentChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnActivePanelChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcDockPanelEvent OnNewDocument { get; set; }` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) |
| `TsgcDockPanelCloseEvent OnPanelClose { get; set; }` | [TsgcDockPanelCloseEvent](../types/TsgcDockPanelCloseEvent.md) |
| `TsgcDockPanelDockEvent OnPanelDock { get; set; }` | [TsgcDockPanelDockEvent](../types/TsgcDockPanelDockEvent.md) |
| `TsgcDockPanelEvent OnPanelStateChange { get; set; }` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) |
| `TsgcDockPanelRestoreEvent OnRestorePanel { get; set; }` | [TsgcDockPanelRestoreEvent](../types/TsgcDockPanelRestoreEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcDockPanels Panels { get; set; }` | [TsgcDockPanels](../types/TsgcDockPanels.md) |
| `bool ShowDocumentArea { get; set; }` | `bool` |
| `int SplitterSize { get; set; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ActivatePanel(TsgcDockPanel aPanel)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool ClosePanel(TsgcDockPanel aPanel)` | `bool` |
| `int CommandCount()` | `int` |
| `void ContentChanged()` | `void` |
| `bool DockPanel(TsgcDockPanel aPanel, TsgcDockZone aZone, TsgcDockPanel aTarget)` | `bool` |
| `bool ExecuteCommand(int aIndex)` | `bool` |
| `bool FloatPanel(TsgcDockPanel aPanel, int aLeft, int aTop)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` |
| `bool HandleFormKey(Key aKey, KeyModifiers aModifiers)` | `bool` |
| `bool HitTest(Point point)` | `bool` |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void ShowPanel(TsgcDockPanel aPanel)` | `void` |
| `void UpdateCommands()` | `void` |


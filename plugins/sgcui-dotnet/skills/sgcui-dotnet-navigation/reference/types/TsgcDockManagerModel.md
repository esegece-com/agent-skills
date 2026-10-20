# TsgcDockManagerModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcDockPanel ActiveDocument { get; }` | [TsgcDockPanel](TsgcDockPanel.md) |
| `TsgcDockPanel ActivePanel { get; }` | [TsgcDockPanel](TsgcDockPanel.md) |
| `bool AllowFloating { get; set; }` | `bool` |
| `int AutoHideDelay { get; set; }` | `int` |
| `TsgcNavigationTabCloseButtons DocumentCloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](TsgcNavigationTabCloseButtons.md) |
| `bool DocumentShowListButton { get; set; }` | `bool` |
| `bool DocumentShowNewButton { get; set; }` | `bool` |
| `TsgcNavigationTabSizing DocumentTabSizing { get; set; }` | [TsgcNavigationTabSizing](TsgcNavigationTabSizing.md) |
| `int FloatCount { get; }` | `int` |
| `TsgcDockGroup FlyoutGroup { get; set; }` | [TsgcDockGroup](TsgcDockGroup.md) |
| `double FlyoutProgress { get; set; }` | `double` |
| `TsgcDockGroup MaximizedGroup { get; }` | [TsgcDockGroup](TsgcDockGroup.md) |
| `int MinPanelSize { get; set; }` | `int` |
| `TsgcUINotifyEvent OnActiveDocumentChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnActivePanelChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcDockPanelEvent OnNewDocument { get; set; }` | [TsgcDockPanelEvent](TsgcDockPanelEvent.md) |
| `TsgcDockPanelCloseEvent OnPanelClose { get; set; }` | [TsgcDockPanelCloseEvent](TsgcDockPanelCloseEvent.md) |
| `TsgcDockPanelDockEvent OnPanelDock { get; set; }` | [TsgcDockPanelDockEvent](TsgcDockPanelDockEvent.md) |
| `TsgcDockPanelEvent OnPanelStateChange { get; set; }` | [TsgcDockPanelEvent](TsgcDockPanelEvent.md) |
| `TsgcDockPanelRestoreEvent OnRestorePanel { get; set; }` | [TsgcDockPanelRestoreEvent](TsgcDockPanelRestoreEvent.md) |
| `TsgcDockPanels Panels { get; set; }` | [TsgcDockPanels](TsgcDockPanels.md) |
| `TsgcDockNode Root { get; }` | [TsgcDockNode](TsgcDockNode.md) |
| `bool ShowDocumentArea { get; set; }` | `bool` |
| `int SplitterSize { get; set; }` | `int` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ActivatePanel(TsgcDockPanel aPanel)` | `void` |
| `int AutoHideCount(TsgcDockSide aSide)` | `int` |
| `TsgcDockGroup AutoHideGroups(TsgcDockSide aSide, int aIndex)` | [TsgcDockGroup](TsgcDockGroup.md) |
| `void BeginUpdate()` | `void` |
| `bool ClosePanel(TsgcDockPanel aPanel)` | `bool` |
| `bool DockPanel(TsgcDockPanel aPanel, TsgcDockZone aZone, TsgcDockPanel aTarget)` | `bool` |
| `void EndUpdate()` | `void` |
| `TsgcDockPanel FindPanel(string aName)` | [TsgcDockPanel](TsgcDockPanel.md) |
| `bool FloatPanel(TsgcDockPanel aPanel, int aLeft, int aTop)` | `bool` |
| `TsgcDockFloat Floats(int aIndex)` | [TsgcDockFloat](TsgcDockFloat.md) |
| `bool LoadLayout(string aJSON)` | `bool` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `void MoveSplitter(TsgcDockSplit aSplit, int aIndex, int aDelta)` | `void` |
| `string SaveLayout()` | `string` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `void SetAutoHide(TsgcDockPanel aPanel, bool aValue)` | `void` |
| `void ShowPanel(TsgcDockPanel aPanel)` | `void` |
| `void ToggleMaximize(TsgcDockPanel aPanel)` | `void` |


# TsgcDockManagerModel

kind: class
unit: sgcNavigation_Dock

## Properties

| Delphi | Type |
| --- | --- |
| `Root: TsgcDockNode (read-only)` | [TsgcDockNode](./TsgcDockNode.md) |
| `FloatCount: Integer (read-only)` | `Integer` |
| `Floats[aIndex: Integer]: TsgcDockFloat (read-only)` | [TsgcDockFloat](./TsgcDockFloat.md) |
| `AutoHideCount[aSide: TsgcDockSide]: Integer (read-only)` | `Integer` |
| `AutoHideGroups[aSide: TsgcDockSide; aIndex: Integer]: TsgcDockGroup (read-only)` | [TsgcDockGroup](./TsgcDockGroup.md) |
| `FlyoutGroup: TsgcDockGroup` | [TsgcDockGroup](./TsgcDockGroup.md) |
| `FlyoutProgress: Double` | `Double` |
| `MaximizedGroup: TsgcDockGroup (read-only)` | [TsgcDockGroup](./TsgcDockGroup.md) |
| `ActivePanel: TsgcDockPanel (read-only)` | [TsgcDockPanel](./TsgcDockPanel.md) |
| `ActiveDocument: TsgcDockPanel (read-only)` | [TsgcDockPanel](./TsgcDockPanel.md) |
| `Panels: TsgcDockPanels` | [TsgcDockPanels](./TsgcDockPanels.md) |
| `SplitterSize: Integer` | `Integer` |
| `MinPanelSize: Integer` | `Integer` |
| `AutoHideDelay: Integer` | `Integer` |
| `AllowFloating: Boolean` | `Boolean` |
| `ShowDocumentArea: Boolean` | `Boolean` |
| `DocumentTabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) |
| `DocumentCloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) |
| `DocumentShowNewButton: Boolean` | `Boolean` |
| `DocumentShowListButton: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |
| `OnPanelClose: TsgcDockPanelCloseEvent` | [TsgcDockPanelCloseEvent](./TsgcDockPanelCloseEvent.md) |
| `OnPanelDock: TsgcDockPanelDockEvent` | [TsgcDockPanelDockEvent](./TsgcDockPanelDockEvent.md) |
| `OnPanelStateChange: TsgcDockPanelEvent` | [TsgcDockPanelEvent](./TsgcDockPanelEvent.md) |
| `OnActivePanelChange: TNotifyEvent` | `TNotifyEvent` |
| `OnActiveDocumentChange: TNotifyEvent` | `TNotifyEvent` |
| `OnNewDocument: TsgcDockPanelEvent` | [TsgcDockPanelEvent](./TsgcDockPanelEvent.md) |
| `OnRestorePanel: TsgcDockPanelRestoreEvent` | [TsgcDockPanelRestoreEvent](./TsgcDockPanelRestoreEvent.md) |

## Methods

```pascal
function GetNamePath: string;
procedure BeginUpdate;
procedure EndUpdate;
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
procedure SetAutoHide(aPanel: TsgcDockPanel; aValue: Boolean);
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
procedure ShowPanel(aPanel: TsgcDockPanel);
procedure ActivatePanel(aPanel: TsgcDockPanel);
procedure ToggleMaximize(aPanel: TsgcDockPanel);
procedure MoveSplitter(aSplit: TsgcDockSplit; aIndex, aDelta: Integer);
function FindPanel(const aName: string): TsgcDockPanel;
function SaveLayout: string;
procedure SaveLayoutToStream(aStream: TStream);
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayout(const aJSON: string): Boolean;
function LoadLayoutFromStream(aStream: TStream): Boolean;
function LoadLayoutFromFile(const aFileName: string): Boolean;
```


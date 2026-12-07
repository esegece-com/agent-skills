# TsgcDockManagerModel

kind: class
unit: sgcNavigation_Dock

## Overview

**Unit:** sgcNavigation_Dock

**TsgcDockManagerModel** is the framework neutral docking manager: the panels, the dock tree, the floats, the auto hidden groups, the dock operations with their events and the layout persistence. Every dock manager owns one (its **Model** property), and it compiles without VCL or FireMonkey, also on Linux64. Part of the Registered edition (SGC_NAVIGATION_ADVANCED). The model is meant to be used from the main thread.

### The dock tree

- **TsgcDockSplit** lays its Children out side by side (dorHorizontal) or stacked (dorVertical), with a splitter between them. Every child has a Size in logical pixels along that axis except the Fill child, which takes the rest.
- **TsgcDockGroup** holds one or more panels shown as tabs, with ActivePanel and Tabs, a TsgcNavigationTabsModel kept in sync with the panels. IsDocuments marks the groups of the document area.
- **Root** is the tree of the dock site. Every **TsgcDockFloat** of Floats has its own Root, its Bounds in screen pixels and its Scale. The auto hidden groups live in AutoHideGroups[side].

Every operation ends with one normalize step: empty groups are removed (one empty document group is kept while ShowDocumentArea is True), splits with a single child collapse, nested splits of the same orientation merge, every split has exactly one Fill child (the one holding the document area, else the last), pinned documents come first in their group and the tabs models are synchronised.

### Related units

| Unit | Role |
| --- | --- |
| sgcNavigation_Dock_Layout | The geometry: sgcDockLayout and sgcDockLayoutFloat compute every rectangle in device pixels, HitTest finds the part under a point, sgcDockComputeDrop the drop target and its guides, and ApplyDrop applies it. |
| sgcNavigation_Dock_Controller | TsgcDockManagerController: the drags, the splitters, the auto hide timers, the dock keys and the "Window" commands, shared by every host. |
| sgcNavigation_Dock_Render | sgcNavigationDockRender, sgcNavigationDockRenderFloat, sgcNavigationDockRenderGuides, sgcNavigationDockSaveToPNG and sgcNavigationDockSaveToSVG, see Headless rendering. |
| sgcNavigation_Dock_Access | The UI Automation tree of the site and of every float. |

### Example

```pascal
uses
  Classes, SysUtils,
  sgcNavigation_Dock, sgcNavigation_Dock_Render;

procedure SaveDockPicture(const aFileName: string);
var
  oModel: TsgcDockManagerModel;
  oPanel: TsgcDockPanel;
begin
  oModel := TsgcDockManagerModel.Create;
  try
    oModel.BeginUpdate;
    try
      oPanel := oModel.Panels.Add;
      oPanel.Name := 'Explorer';
      oPanel.Caption := 'Explorer';
      oPanel := oModel.Panels.Add;
      oPanel.Name := 'Output';
      oPanel.Caption := 'Output';
      oPanel.Placement := dplBottom;
      oPanel := oModel.Panels.Add;
      oPanel.Name := 'main.pas';
      oPanel.Caption := 'main.pas';
      oPanel.Kind := dpkDocument;
    finally
      oModel.EndUpdate;
    end;
    oModel.SetAutoHide(oModel.FindPanel('Output'), True);
    sgcNavigationDockSaveToPNG(oModel, aFileName, 800, 500, 2);
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Root: TsgcDockNode (read-only)` | [TsgcDockNode](./TsgcDockNode.md) | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `FloatCount: Integer (read-only)` | `Integer` | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `Floats[aIndex: Integer]: TsgcDockFloat (read-only)` | [TsgcDockFloat](./TsgcDockFloat.md) | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `AutoHideCount[aSide: TsgcDockSide]: Integer (read-only)` | `Integer` | Read only: the auto hidden groups of a side (dsLeft, dsTop, dsRight, dsBottom). |
| `AutoHideGroups[aSide: TsgcDockSide; aIndex: Integer]: TsgcDockGroup (read-only)` | [TsgcDockGroup](./TsgcDockGroup.md) | Read only: the auto hidden groups of a side (dsLeft, dsTop, dsRight, dsBottom). |
| `FlyoutGroup: TsgcDockGroup` | [TsgcDockGroup](./TsgcDockGroup.md) | The auto hidden group shown in the flyout, nil when it is closed, and its slide progress from 0 to 1. |
| `FlyoutProgress: Double` | `Double` | The auto hidden group shown in the flyout, nil when it is closed, and its slide progress from 0 to 1. |
| `MaximizedGroup: TsgcDockGroup (read-only)` | [TsgcDockGroup](./TsgcDockGroup.md) | Read only: the group that takes the whole dock area, nil when none. |
| `ActivePanel: TsgcDockPanel (read-only)` | [TsgcDockPanel](./TsgcDockPanel.md) | Read only: the active panel and the active document. |
| `ActiveDocument: TsgcDockPanel (read-only)` | [TsgcDockPanel](./TsgcDockPanel.md) | Read only: the active panel and the active document. |
| `Panels: TsgcDockPanels` | [TsgcDockPanels](./TsgcDockPanels.md) | The TsgcDockPanel collection. |
| `SplitterSize: Integer` | `Integer` | The splitter width (5) and the smallest group size along a split (48), in logical pixels. |
| `MinPanelSize: Integer` | `Integer` | The splitter width (5) and the smallest group size along a split (48), in logical pixels. |
| `AutoHideDelay: Integer` | `Integer` | The hover and leave delay of the flyout in milliseconds, 400 by default. |
| `AllowFloating: Boolean` | `Boolean` | Panels can float, default True. The mobile hosts force it to False. |
| `ShowDocumentArea: Boolean` | `Boolean` | Keeps a document area in the centre, default True. |
| `DocumentTabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](./TsgcNavigationTabSizing.md) | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `DocumentCloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](./TsgcNavigationTabCloseButtons.md) | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `DocumentShowNewButton: Boolean` | `Boolean` | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `DocumentShowListButton: Boolean` | `Boolean` | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The theme and the $AARRGGBB accent, 0 uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The theme and the $AARRGGBB accent, 0 uses the accent of the theme. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | The model changed. The hosts lay out and repaint. |
| `OnPanelClose: TsgcDockPanelCloseEvent` | [TsgcDockPanelCloseEvent](./TsgcDockPanelCloseEvent.md) | A panel is about to close. aAllow False keeps it. |
| `OnPanelDock: TsgcDockPanelDockEvent` | [TsgcDockPanelDockEvent](./TsgcDockPanelDockEvent.md) | Before every dock (dzLeft to dzCenter), float (dzFloat) or auto hide change (dzNone). aAllow False refuses it. |
| `OnPanelStateChange: TsgcDockPanelEvent` | [TsgcDockPanelEvent](./TsgcDockPanelEvent.md) | The State of a panel changed. |
| `OnActivePanelChange: TNotifyEvent` | `TNotifyEvent` | ActivePanel or ActiveDocument changed. |
| `OnActiveDocumentChange: TNotifyEvent` | `TNotifyEvent` | ActivePanel or ActiveDocument changed. |
| `OnNewDocument: TsgcDockPanelEvent` | [TsgcDockPanelEvent](./TsgcDockPanelEvent.md) | The new tab button of a document group. aPanel is its active panel, nil when the group is empty. |
| `OnRestorePanel: TsgcDockPanelRestoreEvent` | [TsgcDockPanelRestoreEvent](./TsgcDockPanelRestoreEvent.md) | LoadLayout met a name not in Panels. aPanel was added with the Name, Kind and Caption of the layout. Set its Control, or aAccept False to drop it. |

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

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Groups many changes into one normalize step and one OnChange. |
| `EndUpdate` | Groups many changes into one normalize step and one OnChange. |
| `DockPanel` | Docks a panel. A nil aTarget is the site edge (documents: the edge of the document area, dzCenter: the first document group). dzCenter on a target tabs into its group, a side zone on a target splits its group. Documents only dock into document groups. False when refused. |
| `FloatPanel` | Floats a panel at a screen position in pixels. False when refused. |
| `SetAutoHide` | Auto hides, or docks again, the whole group of a panel. |
| `ClosePanel` | OnPanelClose, then Visible False. The Control is never freed. |
| `ShowPanel` | Shows a hidden panel in its last group when it is alive, else at its Placement. |
| `ActivatePanel` | Selects its tab, opens the flyout of an auto hidden group, raises its float and makes it ActivePanel (ActiveDocument for documents). |
| `ToggleMaximize` | Maximizes the group of the panel to the whole dock area, or restores it. |
| `MoveSplitter` | Moves the splitter after aSplit.Children[aIndex] by aDelta logical pixels. Both neighbours keep MinPanelSize at least. |
| `FindPanel` | The panel with that Name, case insensitive, nil when none. |
| `SaveLayout` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `SaveLayoutToStream` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `SaveLayoutToFile` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `LoadLayout` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `LoadLayoutFromStream` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `LoadLayoutFromFile` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |

## Method details

### BeginUpdate

Groups many changes into one normalize step and one OnChange.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups many changes into one normalize step and one OnChange.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### DockPanel

Docks a panel. A nil aTarget is the site edge (documents: the edge of the document area, dzCenter: the first document group). dzCenter on a target tabs into its group, a side zone on a target splits its group. Documents only dock into document groups. False when refused.

```pascal
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
```

```cpp
bool __fastcall DockPanel(TsgcDockPanel * aPanel, TsgcDockZone aZone, TsgcDockPanel * aTarget = nil);
```

### FloatPanel

Floats a panel at a screen position in pixels. False when refused.

```pascal
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
```

```cpp
bool __fastcall FloatPanel(TsgcDockPanel * aPanel, int aLeft, int aTop);
```

### SetAutoHide

Auto hides, or docks again, the whole group of a panel.

```pascal
procedure SetAutoHide(aPanel: TsgcDockPanel; aValue: Boolean);
```

```cpp
void __fastcall SetAutoHide(TsgcDockPanel * aPanel, bool aValue);
```

### ClosePanel

OnPanelClose, then Visible False. The Control is never freed.

```pascal
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
```

```cpp
bool __fastcall ClosePanel(TsgcDockPanel * aPanel);
```

### ShowPanel

Shows a hidden panel in its last group when it is alive, else at its Placement.

```pascal
procedure ShowPanel(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ShowPanel(TsgcDockPanel * aPanel);
```

### ActivatePanel

Selects its tab, opens the flyout of an auto hidden group, raises its float and makes it ActivePanel (ActiveDocument for documents).

```pascal
procedure ActivatePanel(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ActivatePanel(TsgcDockPanel * aPanel);
```

### ToggleMaximize

Maximizes the group of the panel to the whole dock area, or restores it.

```pascal
procedure ToggleMaximize(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ToggleMaximize(TsgcDockPanel * aPanel);
```

### MoveSplitter

Moves the splitter after aSplit.Children[aIndex] by aDelta logical pixels. Both neighbours keep MinPanelSize at least.

```pascal
procedure MoveSplitter(aSplit: TsgcDockSplit; aIndex, aDelta: Integer);
```

```cpp
void __fastcall MoveSplitter(TsgcDockSplit * aSplit, int aIndex, int aDelta);
```

### FindPanel

The panel with that Name, case insensitive, nil when none.

```pascal
function FindPanel(const aName: string): TsgcDockPanel;
```

```cpp
TsgcDockPanel * __fastcall FindPanel(const UnicodeString aName);
```

### SaveLayout

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### SaveLayoutToStream

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
procedure SaveLayoutToStream(aStream: TStream);
```

```cpp
void __fastcall SaveLayoutToStream(TStream * aStream);
```

### SaveLayoutToFile

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayout

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

### LoadLayoutFromStream

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
function LoadLayoutFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromStream(TStream * aStream);
```

### LoadLayoutFromFile

The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence.

```pascal
function LoadLayoutFromFile(const aFileName: string): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```


# TsgcDockManagerModel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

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

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The theme and the $AARRGGBB accent, 0 uses the accent of the theme. |
| `TsgcDockPanel ActiveDocument { get; }` | [TsgcDockPanel](TsgcDockPanel.md) | Read only: the active panel and the active document. |
| `TsgcDockPanel ActivePanel { get; }` | [TsgcDockPanel](TsgcDockPanel.md) | Read only: the active panel and the active document. |
| `bool AllowFloating { get; set; }` | `bool` | Panels can float, default True. The mobile hosts force it to False. |
| `int AutoHideDelay { get; set; }` | `int` | The hover and leave delay of the flyout in milliseconds, 400 by default. |
| `TsgcNavigationTabCloseButtons DocumentCloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](TsgcNavigationTabCloseButtons.md) | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `bool DocumentShowListButton { get; set; }` | `bool` | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `bool DocumentShowNewButton { get; set; }` | `bool` | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `TsgcNavigationTabSizing DocumentTabSizing { get; set; }` | [TsgcNavigationTabSizing](TsgcNavigationTabSizing.md) | Copied to the tabs of every document group: tsFit, tcbAlways, False and True by default. |
| `int FloatCount { get; }` | `int` | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `TsgcDockGroup FlyoutGroup { get; set; }` | [TsgcDockGroup](TsgcDockGroup.md) | The auto hidden group shown in the flyout, nil when it is closed, and its slide progress from 0 to 1. |
| `double FlyoutProgress { get; set; }` | `double` | The auto hidden group shown in the flyout, nil when it is closed, and its slide progress from 0 to 1. |
| `TsgcDockGroup MaximizedGroup { get; }` | [TsgcDockGroup](TsgcDockGroup.md) | Read only: the group that takes the whole dock area, nil when none. |
| `int MinPanelSize { get; set; }` | `int` | The splitter width (5) and the smallest group size along a split (48), in logical pixels. |
| `TsgcUINotifyEvent OnActiveDocumentChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | ActivePanel or ActiveDocument changed. |
| `TsgcUINotifyEvent OnActivePanelChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | ActivePanel or ActiveDocument changed. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | The model changed. The hosts lay out and repaint. |
| `TsgcDockPanelEvent OnNewDocument { get; set; }` | [TsgcDockPanelEvent](TsgcDockPanelEvent.md) | The new tab button of a document group. aPanel is its active panel, nil when the group is empty. |
| `TsgcDockPanelCloseEvent OnPanelClose { get; set; }` | [TsgcDockPanelCloseEvent](TsgcDockPanelCloseEvent.md) | A panel is about to close. aAllow False keeps it. |
| `TsgcDockPanelDockEvent OnPanelDock { get; set; }` | [TsgcDockPanelDockEvent](TsgcDockPanelDockEvent.md) | Before every dock (dzLeft to dzCenter), float (dzFloat) or auto hide change (dzNone). aAllow False refuses it. |
| `TsgcDockPanelEvent OnPanelStateChange { get; set; }` | [TsgcDockPanelEvent](TsgcDockPanelEvent.md) | The State of a panel changed. |
| `TsgcDockPanelRestoreEvent OnRestorePanel { get; set; }` | [TsgcDockPanelRestoreEvent](TsgcDockPanelRestoreEvent.md) | LoadLayout met a name not in Panels. aPanel was added with the Name, Kind and Caption of the layout. Set its Control, or aAccept False to drop it. |
| `TsgcDockPanels Panels { get; set; }` | [TsgcDockPanels](TsgcDockPanels.md) | The TsgcDockPanel collection. |
| `TsgcDockNode Root { get; }` | [TsgcDockNode](TsgcDockNode.md) | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `bool ShowDocumentArea { get; set; }` | `bool` | Keeps a document area in the centre, default True. |
| `int SplitterSize { get; set; }` | `int` | The splitter width (5) and the smallest group size along a split (48), in logical pixels. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The theme and the $AARRGGBB accent, 0 uses the accent of the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ActivatePanel(TsgcDockPanel aPanel)` | `void` | Selects its tab, opens the flyout of an auto hidden group, raises its float and makes it ActivePanel (ActiveDocument for documents). |
| `int AutoHideCount(TsgcDockSide aSide)` | `int` | Read only: the auto hidden groups of a side (dsLeft, dsTop, dsRight, dsBottom). |
| `TsgcDockGroup AutoHideGroups(TsgcDockSide aSide, int aIndex)` | [TsgcDockGroup](TsgcDockGroup.md) | Read only: the auto hidden groups of a side (dsLeft, dsTop, dsRight, dsBottom). |
| `void BeginUpdate()` | `void` | Groups many changes into one normalize step and one OnChange. |
| `bool ClosePanel(TsgcDockPanel aPanel)` | `bool` | OnPanelClose, then Visible False. The Control is never freed. |
| `bool DockPanel(TsgcDockPanel aPanel, TsgcDockZone aZone, TsgcDockPanel aTarget)` | `bool` | Docks a panel. A nil aTarget is the site edge (documents: the edge of the document area, dzCenter: the first document group). dzCenter on a target tabs into its group, a side zone on a target splits its group. Documents only dock into document groups. False when refused. |
| `void EndUpdate()` | `void` | Groups many changes into one normalize step and one OnChange. |
| `TsgcDockPanel FindPanel(string aName)` | [TsgcDockPanel](TsgcDockPanel.md) | The panel with that Name, case insensitive, nil when none. |
| `bool FloatPanel(TsgcDockPanel aPanel, int aLeft, int aTop)` | `bool` | Floats a panel at a screen position in pixels. False when refused. |
| `TsgcDockFloat Floats(int aIndex)` | [TsgcDockFloat](TsgcDockFloat.md) | Read only: the tree of the site and the floats, in z-order with the last on top. |
| `bool LoadLayout(string aJSON)` | `bool` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `void MoveSplitter(TsgcDockSplit aSplit, int aIndex, int aDelta)` | `void` | Moves the splitter after aSplit.Children[aIndex] by aDelta logical pixels. Both neighbours keep MinPanelSize at least. |
| `string SaveLayout()` | `string` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `void SaveLayoutToFile(string aFileName)` | `void` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `void SaveLayoutToStream(Stream aStream)` | `void` | The layout as JSON, UTF-8 without BOM in streams and files (a BOM is skipped on load). See Layout persistence. |
| `void SetAutoHide(TsgcDockPanel aPanel, bool aValue)` | `void` | Auto hides, or docks again, the whole group of a panel. |
| `void ShowPanel(TsgcDockPanel aPanel)` | `void` | Shows a hidden panel in its last group when it is alive, else at its Placement. |
| `void ToggleMaximize(TsgcDockPanel aPanel)` | `void` | Maximizes the group of the panel to the whole dock area, or restores it. |


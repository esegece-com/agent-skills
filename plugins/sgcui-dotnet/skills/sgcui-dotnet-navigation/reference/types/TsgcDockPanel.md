# TsgcDockPanel

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Overview

**Unit:** sgcNavigation_Dock

**TsgcDockPanel** is one dockable window of a docking manager, an item of the **Panels** collection (TsgcDockPanels) of TsgcVCLDockManager, TsgcFMXDockManager, the .NET dock managers and TsgcDockManagerModel. A panel is a tool panel (dpkTool) that docks on a side, auto hides and floats, or a document (dpkDocument) that lives in the tabbed document area. The panel shows its **Control**, the user content, and the dock manager never frees it. Part of the Registered edition (SGC_NAVIGATION_ADVANCED).

### Initial placement

A panel that no loaded layout mentions is placed in collection order: documents tab into the first document group, side panels with the same GroupName tab together and the groups of one side stack along that side, and dplFloat panels float at FloatWidth by FloatHeight, cascaded. While a panel keeps its initial placement, a change of Kind, Placement or GroupName places it again. See Docking.

### Example

```csharp
TsgcDockPanel oPanel = FDock.Panels.Add();
oPanel.Name = "Properties";
oPanel.Caption = "Properties";
oPanel.Placement = TsgcDockPlacement.dplRight;
oPanel.GroupName = "inspect";
oPanel.Control = aProperties;
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) | Read only: the content rectangle of its group in the last layout, in pixels of its host. |
| `bool CanAutoHide { get; set; }` | `bool` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `bool CanFloat { get; set; }` | `bool` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `bool CanMaximize { get; set; }` | `bool` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `string Caption { get; set; }` | `string` | The text of the caption, the tab and the auto hide tab, and its hint. |
| `bool Closable { get; set; }` | `bool` | Shows the close button and allows ClosePanel, default True. |
| `TsgcDockPanels Collection { get; }` | [TsgcDockPanels](TsgcDockPanels.md) | |
| `object Control { get; set; }` | `object` | The user content: a VCL or FireMonkey TControl in Delphi, a Control in WinForms, a UIElement in WPF and a Control in Avalonia. |
| `int DockSize { get; set; }` | `int` | The size of the panel when it docks on a side, in logical pixels, 240 by default. |
| `int FloatHeight { get; set; }` | `int` | The size of its float window in logical pixels, 320 by 240 by default. |
| `int FloatIndex { get; }` | `int` | Read only: the float that holds the panel, -1 when it does not float. |
| `int FloatWidth { get; set; }` | `int` | The size of its float window in logical pixels, 320 by 240 by default. |
| `string Glyph { get; set; }` | `string` | The icon from the Images of the dock manager (default -1), or a glyph text when there is no image, as for the tabs. |
| `TsgcDockGroup Group { get; }` | [TsgcDockGroup](TsgcDockGroup.md) | Read only: the TsgcDockGroup that holds the panel. |
| `string GroupName { get; set; }` | `string` | The panels of one side with the same GroupName share one tabbed group. |
| `string Hint { get; set; }` | `string` | The text of the caption, the tab and the auto hide tab, and its hint. |
| `int ImageIndex { get; set; }` | `int` | The icon from the Images of the dock manager (default -1), or a glyph text when there is no image, as for the tabs. |
| `int Index { get; set; }` | `int` | |
| `TsgcDockPanelKind Kind { get; set; }` | [TsgcDockPanelKind](TsgcDockPanelKind.md) | dpkTool (default) or dpkDocument. |
| `bool Modified { get; set; }` | `bool` | Documents: mapped to the tab of the panel. Pinned documents come first in their group. Both False by default. |
| `string Name { get; set; }` | `string` | The persistence key, required by SaveLayout. Only named panels are saved, and FindPanel matches it case insensitive. |
| `bool Pinned { get; set; }` | `bool` | Documents: mapped to the tab of the panel. Pinned documents come first in their group. Both False by default. |
| `TsgcDockPlacement Placement { get; set; }` | [TsgcDockPlacement](TsgcDockPlacement.md) | Where the panel goes the first time: dplLeft, dplTop, dplRight, dplBottom, dplDocument or dplFloat. dplLeft for tools and dplDocument for documents by default. |
| `TsgcDockPanelState State { get; }` | [TsgcDockPanelState](TsgcDockPanelState.md) | Read only: dpsDocked, dpsAutoHide, dpsFloating or dpsHidden. |
| `long Tag { get; set; }` | `long` | A free value for the application, 0 by default. |
| `bool Visible { get; set; }` | `bool` | False hides (closes) the panel, default True. ShowPanel shows it again. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `bool ShouldSerializePlacement()` | `bool` | |
| `string ToString()` | `string` | |


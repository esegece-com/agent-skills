# TsgcDockPanel

kind: class
unit: sgcNavigation_Dock

## Overview

**Unit:** sgcNavigation_Dock

**TsgcDockPanel** is one dockable window of a docking manager, an item of the **Panels** collection (TsgcDockPanels) of TsgcVCLDockManager, TsgcFMXDockManager, the .NET dock managers and TsgcDockManagerModel. A panel is a tool panel (dpkTool) that docks on a side, auto hides and floats, or a document (dpkDocument) that lives in the tabbed document area. The panel shows its **Control**, the user content, and the dock manager never frees it. Part of the Registered edition (SGC_NAVIGATION_ADVANCED).

### Initial placement

A panel that no loaded layout mentions is placed in collection order: documents tab into the first document group, side panels with the same GroupName tab together and the groups of one side stack along that side, and dplFloat panels float at FloatWidth by FloatHeight, cascaded. While a panel keeps its initial placement, a change of Kind, Placement or GroupName places it again. See Docking.

### Example

```pascal
var
  oPanel: TsgcDockPanel;
begin
  // two tool panels tabbed together on the right
  oPanel := sgcDock.Panels.Add;
  oPanel.Name := 'Properties';
  oPanel.Caption := 'Properties';
  oPanel.Placement := dplRight;
  oPanel.GroupName := 'inspect';
  oPanel.Control := pnlProperties;

  oPanel := sgcDock.Panels.Add;
  oPanel.Name := 'Events';
  oPanel.Caption := 'Events';
  oPanel.Placement := dplRight;
  oPanel.GroupName := 'inspect';
  oPanel.CanFloat := False;
  oPanel.Control := pnlEvents;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `State: TsgcDockPanelState (read-only)` | [TsgcDockPanelState](./TsgcDockPanelState.md) | Read only: dpsDocked, dpsAutoHide, dpsFloating or dpsHidden. |
| `Group: TsgcDockGroup (read-only)` | [TsgcDockGroup](./TsgcDockGroup.md) | Read only: the TsgcDockGroup that holds the panel. |
| `BoundsRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) | Read only: the content rectangle of its group in the last layout, in pixels of its host. |
| `FloatIndex: Integer (read-only)` | `Integer` | Read only: the float that holds the panel, -1 when it does not float. |
| `Name: string` | `string` | The persistence key, required by SaveLayout. Only named panels are saved, and FindPanel matches it case insensitive. |
| `Caption: string` | `string` | The text of the caption, the tab and the auto hide tab, and its hint. |
| `Hint: string` | `string` | The text of the caption, the tab and the auto hide tab, and its hint. |
| `ImageIndex: Integer` | `Integer` | The icon from the Images of the dock manager (default -1), or a glyph text when there is no image, as for the tabs. |
| `Glyph: string` | `string` | The icon from the Images of the dock manager (default -1), or a glyph text when there is no image, as for the tabs. |
| `Kind: TsgcDockPanelKind` | [TsgcDockPanelKind](./TsgcDockPanelKind.md) | dpkTool (default) or dpkDocument. |
| `Control: TComponent` | `TComponent` | The user content: a VCL or FireMonkey TControl in Delphi, a Control in WinForms, a UIElement in WPF and a Control in Avalonia. |
| `Visible: Boolean` | `Boolean` | False hides (closes) the panel, default True. ShowPanel shows it again. |
| `Closable: Boolean` | `Boolean` | Shows the close button and allows ClosePanel, default True. |
| `CanFloat: Boolean` | `Boolean` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `CanAutoHide: Boolean` | `Boolean` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `CanMaximize: Boolean` | `Boolean` | The panel can float, auto hide (tool panels only) and maximize its group, all True by default. A drag of a panel that cannot float shows the guides only. |
| `Pinned: Boolean` | `Boolean` | Documents: mapped to the tab of the panel. Pinned documents come first in their group. Both False by default. |
| `Modified: Boolean` | `Boolean` | Documents: mapped to the tab of the panel. Pinned documents come first in their group. Both False by default. |
| `Placement: TsgcDockPlacement` | [TsgcDockPlacement](./TsgcDockPlacement.md) | Where the panel goes the first time: dplLeft, dplTop, dplRight, dplBottom, dplDocument or dplFloat. dplLeft for tools and dplDocument for documents by default. |
| `GroupName: string` | `string` | The panels of one side with the same GroupName share one tabbed group. |
| `DockSize: Integer` | `Integer` | The size of the panel when it docks on a side, in logical pixels, 240 by default. |
| `FloatWidth: Integer` | `Integer` | The size of its float window in logical pixels, 320 by 240 by default. |
| `FloatHeight: Integer` | `Integer` | The size of its float window in logical pixels, 320 by 240 by default. |
| `Tag: TsgcNavigationTag` | `TsgcNavigationTag` | A free value for the application, 0 by default. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
```


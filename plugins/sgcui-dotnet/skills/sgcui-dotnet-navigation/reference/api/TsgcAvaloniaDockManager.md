# TsgcAvaloniaDockManager

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia
delphi: TsgcVCLDockManager, TsgcFMXDockManager (unit sgcNavigation_Dock_VCL)

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Dock_VCL

**TsgcVCLDockManager** is the VCL docking manager, for Windows, Win32 and Win64, every Delphi version from Delphi 7. It owns a TsgcDockManagerModel and its controller, publishes the properties of the model and paints the dock site with the same renderer as the FireMonkey and .NET dock managers. Tool panels dock on the four sides, in nested splits with splitters and in tabbed groups, they auto hide to the side strips and float in their own windows, and the tabbed document area fills the centre. The component is on the **SGC Navigation** palette page and is aligned to the client area by default. The docking manager is part of the Registered edition (SGC_NAVIGATION_ADVANCED). See Docking for the overview.

### Panels and content

Every dockable window is a TsgcDockPanel of **Panels**. At design time drop the controls on the dock manager and link each one to a panel through its **Control** property. After every layout the dock manager places the content itself:

- The Control of every visible panel gets the site, the flyout or its float window as Parent, the content rectangle of its group as BoundsRect (mirrored in right to left) and Visible True only when it is the active panel of its group.
- Hidden and auto hidden panels keep the site as Parent with Visible False. The dock manager never frees a Control.
- The site never aligns its children, so Align and Anchors of the content are ignored. A TPanel or a TFrame is the advised content. A TGraphicControl works too, but a wrapper keeps the focus and the painting simple.

### Windows of the dock manager

- Floats: one borderless tool window per float, owned by the form of the site and shown without activation. It paints its own caption and border and hosts the content of its panels. Each float window is its own UI Automation root. No float window is created at design time.
- Drop guides: a click through layered window over the hovered site or float, painted with UpdateLayeredWindow, see Drag and drop.
- Keys: a WindowProc hook of the parent form takes the dock keys and reports the focus moves, see Keyboard and focus. The panel menu and the tab list are runtime popup menus.

### Example

```csharp
using System.Windows.Forms;
using esegece.sgcNavigation;

public partial class MainForm : Form
{
    private TsgcWinFormsDockManager FDock;

    private void CreateDocking(Control aExplorer, Control aMain)
    {
        FDock = new TsgcWinFormsDockManager();
        FDock.Dock = DockStyle.Fill;

        TsgcDockPanel oPanel = FDock.Panels.Add();
        oPanel.Name = "Explorer";
        oPanel.Caption = "Explorer";
        oPanel.Placement = TsgcDockPlacement.dplLeft;
        oPanel.Control = aExplorer;

        oPanel = FDock.Panels.Add();
        oPanel.Name = "main.cs";
        oPanel.Caption = "main.cs";
        oPanel.Kind = TsgcDockPanelKind.dpkDocument;
        oPanel.Control = aMain;

        FDock.OnPanelClose = OnDockPanelClose;
        Controls.Add(FDock);
    }

    private void OnDockPanelClose(object Sender, TsgcDockPanel aPanel, ref bool aAllow)
    {
        // a modified document asks first
        if (aPanel.Modified)
            aAllow = MessageBox.Show("Discard the changes?", "Close",
                MessageBoxButtons.YesNo) == DialogResult.Yes;
    }
}
```

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDockManager x:Name="AvaloniaDockManager1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The theme of the site, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `bool AllowFloating { get; set; }` | `bool` | Panels can float in their own windows, default True, see Floating windows. |
| `int AutoHideDelay { get; set; }` | `int` | The hover and leave delay of the auto hide flyout in milliseconds, 400 by default, see Auto hide. |
| `TsgcDockManagerController Controller { get; }` | [TsgcDockManagerController](../types/TsgcDockManagerController.md) | Public. The dock manager model, with the dock tree, the floats and the rest of the operations, and the controller with the mouse and keyboard rules. |
| `TsgcNavigationTabCloseButtons DocumentCloseButtons { get; set; }` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `bool DocumentShowListButton { get; set; }` | `bool` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `bool DocumentShowNewButton { get; set; }` | `bool` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `TsgcNavigationTabSizing DocumentTabSizing { get; set; }` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `uint FrameCount { get; }` | `uint` | |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | The image list of the ImageIndex of the panels, shown in the captions, the tabs and the auto hide tabs. |
| `int MaxFPS { get; set; }` | `int` | |
| `int MinPanelSize { get; set; }` | `int` | The smallest size of a docked group along a split in logical pixels, 48 by default. |
| `TsgcDockManagerModel Model { get; }` | [TsgcDockManagerModel](../types/TsgcDockManagerModel.md) | Public. The dock manager model, with the dock tree, the floats and the rest of the operations, and the controller with the mouse and keyboard rules. |
| `TsgcUINotifyEvent OnActiveDocumentChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The active panel or the active document changed. |
| `TsgcUINotifyEvent OnActivePanelChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The active panel or the active document changed. |
| `TsgcDockPanelEvent OnNewDocument { get; set; }` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | The new tab button of a document group was clicked. aPanel is the active panel of that group, nil when the group is empty. |
| `TsgcDockPanelCloseEvent OnPanelClose { get; set; }` | [TsgcDockPanelCloseEvent](../types/TsgcDockPanelCloseEvent.md) | A panel is about to close by its close button, its menu, the close button of its tab, Shift+Esc or ClosePanel. Set aAllow to False to keep it. |
| `TsgcDockPanelDockEvent OnPanelDock { get; set; }` | [TsgcDockPanelDockEvent](../types/TsgcDockPanelDockEvent.md) | Fired before every dock (aZone dzLeft to dzCenter), float (dzFloat) or auto hide change (dzNone). Set aAllow to False to refuse it. |
| `TsgcDockPanelEvent OnPanelStateChange { get; set; }` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | The State of a panel changed: docked, auto hidden, floating or hidden. |
| `TsgcDockPanelRestoreEvent OnRestorePanel { get; set; }` | [TsgcDockPanelRestoreEvent](../types/TsgcDockPanelRestoreEvent.md) | LoadLayout met a panel name that is not in Panels. aPanel was added with the Name, Kind and Caption of the layout: set its Control, or set aAccept to False to drop it. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcDockPanels Panels { get; set; }` | [TsgcDockPanels](../types/TsgcDockPanels.md) | The panels, a collection of TsgcDockPanel. Panels.Add adds a panel and returns it. |
| `bool ShowDocumentArea { get; set; }` | `bool` | Shows the tabbed document area in the centre, default True. While it is True at least one document group exists, possibly empty. |
| `int SplitterSize { get; set; }` | `int` | The width of the splitters in logical pixels, 5 by default. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | The theme of the site, see Themes. AccentColor 0 (default) uses the accent of the theme. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ActivatePanel(TsgcDockPanel aPanel)` | `void` | Selects the tab of the panel, opens the flyout of an auto hidden group, raises its float window and makes it the active panel. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `bool ClosePanel(TsgcDockPanel aPanel)` | `bool` | Fires OnPanelClose and hides the panel (Visible False). The Control is not freed. |
| `int CommandCount()` | `int` | |
| `void ContentChanged()` | `void` | |
| `bool DockPanel(TsgcDockPanel aPanel, TsgcDockZone aZone, TsgcDockPanel aTarget)` | `bool` | Docks a panel. A nil aTarget is the edge of the site (for a document, the edge of the document area). dzCenter on a target tabs the panel into the group of the target, a side zone splits that group. False when refused. |
| `bool ExecuteCommand(int aIndex)` | `bool` | |
| `bool FloatPanel(TsgcDockPanel aPanel, int aLeft, int aTop)` | `bool` | Floats a panel at a screen position in pixels. False when refused, for example when AllowFloating or the CanFloat of the panel is False. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool GetCommand(int aIndex, ref TsgcUICommandInfo aInfo)` | `bool` | |
| `bool GetCommandImage(int aIndex, out TsgcUIARGBBuffer aImage)` | `bool` | |
| `bool HandleFormKey(Key aKey, KeyModifiers aModifiers)` | `bool` | |
| `bool HitTest(Point point)` | `bool` | |
| `bool LoadLayout(string aJSON)` | `bool` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `string SaveLayout()` | `string` | The layout as JSON text, see Layout persistence. |
| `void SaveLayoutToFile(string aFileName)` | `void` | The layout as JSON text, see Layout persistence. |
| `void SaveLayoutToStream(Stream aStream)` | `void` | The layout as JSON text, see Layout persistence. |
| `void ShowPanel(TsgcDockPanel aPanel)` | `void` | Shows a hidden panel in its last group when that group still exists, else at its Placement. |
| `void UpdateCommands()` | `void` | |


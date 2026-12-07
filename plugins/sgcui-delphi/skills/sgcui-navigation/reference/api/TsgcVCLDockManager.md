# TsgcVCLDockManager

unit: sgcNavigation_Dock_VCL

Add `sgcNavigation_Dock_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
uses
  Classes, SysUtils, Controls, Forms, ExtCtrls, StdCtrls, Dialogs,
  sgcNavigation_Dock, sgcNavigation_Dock_VCL;

procedure TfrmMain.CreateDocking;
var
  oPanel: TsgcDockPanel;
begin
  FDock := TsgcVCLDockManager.Create(Self);
  FDock.Parent := Self;

  oPanel := FDock.Panels.Add;
  oPanel.Name := 'Explorer';
  oPanel.Caption := 'Explorer';
  oPanel.Placement := dplLeft;
  oPanel.Control := pnlExplorer;

  oPanel := FDock.Panels.Add;
  oPanel.Name := 'Output';
  oPanel.Caption := 'Output';
  oPanel.Placement := dplBottom;
  oPanel.DockSize := 180;
  oPanel.Control := pnlOutput;

  oPanel := FDock.Panels.Add;
  oPanel.Name := 'main.pas';
  oPanel.Caption := 'main.pas';
  oPanel.Kind := dpkDocument;
  oPanel.Control := memMain;

  FDock.OnPanelClose := OnDockPanelClose;
  if FileExists(FLayoutFile) then
    FDock.LoadLayoutFromFile(FLayoutFile);
end;

procedure TfrmMain.OnDockPanelClose(Sender: TObject; aPanel: TsgcDockPanel;
  var aAllow: Boolean);
begin
  // a modified document asks first
  if aPanel.Modified then
    aAllow := MessageDlg('Discard the changes?', mtConfirmation,
      [mbYes, mbNo], 0) = mrYes;
end;

procedure TfrmMain.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  FDock.SaveLayoutToFile(FLayoutFile);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDockManagerModel (read-only)` | [TsgcDockManagerModel](../types/TsgcDockManagerModel.md) | `__property TsgcDockManagerModel * Model /* read-only */;` | Public. The dock manager model, with the dock tree, the floats and the rest of the operations, and the controller with the mouse and keyboard rules. |
| `Controller: TsgcDockManagerController (read-only)` | [TsgcDockManagerController](../types/TsgcDockManagerController.md) | `__property TsgcDockManagerController * Controller /* read-only */;` | Public. The dock manager model, with the dock tree, the floats and the rest of the operations, and the controller with the mouse and keyboard rules. |
| `Panels: TsgcDockPanels` | [TsgcDockPanels](../types/TsgcDockPanels.md) | `__property TsgcDockPanels * Panels;` | The panels, a collection of TsgcDockPanel. Panels.Add adds a panel and returns it. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the panels, shown in the captions, the tabs and the auto hide tabs. |
| `SplitterSize: Integer` | `Integer` | `__property int SplitterSize;` | The width of the splitters in logical pixels, 5 by default. |
| `MinPanelSize: Integer` | `Integer` | `__property int MinPanelSize;` | The smallest size of a docked group along a split in logical pixels, 48 by default. |
| `AutoHideDelay: Integer` | `Integer` | `__property int AutoHideDelay;` | The hover and leave delay of the auto hide flyout in milliseconds, 400 by default, see Auto hide. |
| `AllowFloating: Boolean` | `Boolean` | `__property bool AllowFloating;` | Panels can float in their own windows, default True, see Floating windows. |
| `ShowDocumentArea: Boolean` | `Boolean` | `__property bool ShowDocumentArea;` | Shows the tabbed document area in the centre, default True. While it is True at least one document group exists, possibly empty. |
| `DocumentTabSizing: TsgcNavigationTabSizing` | [TsgcNavigationTabSizing](../types/TsgcNavigationTabSizing.md) | `__property TsgcNavigationTabSizing DocumentTabSizing;` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `DocumentCloseButtons: TsgcNavigationTabCloseButtons` | [TsgcNavigationTabCloseButtons](../types/TsgcNavigationTabCloseButtons.md) | `__property TsgcNavigationTabCloseButtons DocumentCloseButtons;` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `DocumentShowNewButton: Boolean` | `Boolean` | `__property bool DocumentShowNewButton;` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `DocumentShowListButton: Boolean` | `Boolean` | `__property bool DocumentShowListButton;` | Copied to the tabs of every document group: tsFit (default), tcbAlways (default), False (default) and True (default). See Documents. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the site, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the site, see Themes. AccentColor 0 (default) uses the accent of the theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnPanelClose: TsgcDockPanelCloseEvent` | [TsgcDockPanelCloseEvent](../types/TsgcDockPanelCloseEvent.md) | `__property TsgcDockPanelCloseEvent OnPanelClose;` | A panel is about to close by its close button, its menu, the close button of its tab, Shift+Esc or ClosePanel. Set aAllow to False to keep it. |
| `OnPanelDock: TsgcDockPanelDockEvent` | [TsgcDockPanelDockEvent](../types/TsgcDockPanelDockEvent.md) | `__property TsgcDockPanelDockEvent OnPanelDock;` | Fired before every dock (aZone dzLeft to dzCenter), float (dzFloat) or auto hide change (dzNone). Set aAllow to False to refuse it. |
| `OnPanelStateChange: TsgcDockPanelEvent` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | `__property TsgcDockPanelEvent OnPanelStateChange;` | The State of a panel changed: docked, auto hidden, floating or hidden. |
| `OnActivePanelChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActivePanelChange;` | The active panel or the active document changed. |
| `OnActiveDocumentChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActiveDocumentChange;` | The active panel or the active document changed. |
| `OnRestorePanel: TsgcDockPanelRestoreEvent` | [TsgcDockPanelRestoreEvent](../types/TsgcDockPanelRestoreEvent.md) | `__property TsgcDockPanelRestoreEvent OnRestorePanel;` | LoadLayout met a panel name that is not in Panels. aPanel was added with the Name, Kind and Caption of the layout: set its Control, or set aAccept to False to drop it. |
| `OnNewDocument: TsgcDockPanelEvent` | [TsgcDockPanelEvent](../types/TsgcDockPanelEvent.md) | `__property TsgcDockPanelEvent OnNewDocument;` | The new tab button of a document group was clicked. aPanel is the active panel of that group, nil when the group is empty. |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
procedure ShowPanel(aPanel: TsgcDockPanel);
procedure ActivatePanel(aPanel: TsgcDockPanel);
function SaveLayout: string;
procedure SaveLayoutToStream(aStream: TStream);
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayout(const aJSON: string): Boolean;
function LoadLayoutFromStream(aStream: TStream): Boolean;
function LoadLayoutFromFile(const aFileName: string): Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall DockPanel(TsgcDockPanel * aPanel, TsgcDockZone aZone, TsgcDockPanel * aTarget = nil);
bool __fastcall FloatPanel(TsgcDockPanel * aPanel, int aLeft, int aTop);
bool __fastcall ClosePanel(TsgcDockPanel * aPanel);
void __fastcall ShowPanel(TsgcDockPanel * aPanel);
void __fastcall ActivatePanel(TsgcDockPanel * aPanel);
UnicodeString __fastcall SaveLayout();
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayout(const UnicodeString aJSON);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `DockPanel` | Docks a panel. A nil aTarget is the edge of the site (for a document, the edge of the document area). dzCenter on a target tabs the panel into the group of the target, a side zone splits that group. False when refused. |
| `FloatPanel` | Floats a panel at a screen position in pixels. False when refused, for example when AllowFloating or the CanFloat of the panel is False. |
| `ClosePanel` | Fires OnPanelClose and hides the panel (Visible False). The Control is not freed. |
| `ShowPanel` | Shows a hidden panel in its last group when that group still exists, else at its Placement. |
| `ActivatePanel` | Selects the tab of the panel, opens the flyout of an auto hidden group, raises its float window and makes it the active panel. |
| `SaveLayout` | The layout as JSON text, see Layout persistence. |
| `SaveLayoutToStream` | The layout as JSON text, see Layout persistence. |
| `SaveLayoutToFile` | The layout as JSON text, see Layout persistence. |
| `LoadLayout` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |
| `LoadLayoutFromStream` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |
| `LoadLayoutFromFile` | Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor. |

## Method details

### DockPanel

Docks a panel. A nil aTarget is the edge of the site (for a document, the edge of the document area). dzCenter on a target tabs the panel into the group of the target, a side zone splits that group. False when refused.

```pascal
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
```

```cpp
bool __fastcall DockPanel(TsgcDockPanel * aPanel, TsgcDockZone aZone, TsgcDockPanel * aTarget = nil);
```

### FloatPanel

Floats a panel at a screen position in pixels. False when refused, for example when AllowFloating or the CanFloat of the panel is False.

```pascal
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
```

```cpp
bool __fastcall FloatPanel(TsgcDockPanel * aPanel, int aLeft, int aTop);
```

### ClosePanel

Fires OnPanelClose and hides the panel (Visible False). The Control is not freed.

```pascal
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
```

```cpp
bool __fastcall ClosePanel(TsgcDockPanel * aPanel);
```

### ShowPanel

Shows a hidden panel in its last group when that group still exists, else at its Placement.

```pascal
procedure ShowPanel(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ShowPanel(TsgcDockPanel * aPanel);
```

### ActivatePanel

Selects the tab of the panel, opens the flyout of an auto hidden group, raises its float window and makes it the active panel.

```pascal
procedure ActivatePanel(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ActivatePanel(TsgcDockPanel * aPanel);
```

### SaveLayout

The layout as JSON text, see Layout persistence.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

### SaveLayoutToStream

The layout as JSON text, see Layout persistence.

```pascal
procedure SaveLayoutToStream(aStream: TStream);
```

```cpp
void __fastcall SaveLayoutToStream(TStream * aStream);
```

### SaveLayoutToFile

The layout as JSON text, see Layout persistence.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayout

Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

### LoadLayoutFromStream

Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor.

```pascal
function LoadLayoutFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromStream(TStream * aStream);
```

### LoadLayoutFromFile

Applies a saved layout. False, and nothing changes, when the text is not a layout. The loaded floats are kept inside the work area of their monitor.

```pascal
function LoadLayoutFromFile(const aFileName: string): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```


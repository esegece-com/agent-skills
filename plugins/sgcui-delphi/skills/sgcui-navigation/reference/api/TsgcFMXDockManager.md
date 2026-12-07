# TsgcFMXDockManager

unit: sgcNavigation_Dock_FMX

Add `sgcNavigation_Dock_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Dock_FMX

**TsgcFMXDockManager** is the FireMonkey docking manager, from Delphi XE6 on (SGC_NAVIGATION_FMX). It has the same panels, properties, methods and events as TsgcVCLDockManager over the same TsgcDockManagerModel, and the same pixels from the same renderer. The docking manager is part of the Registered edition (SGC_NAVIGATION_ADVANCED). See Docking for the overview.

### Content

The Control of a TsgcDockPanel is a FireMonkey TControl. After every layout it gets the site, the flyout or its float window as Parent, the content rectangle of its group in logical units (mirrored in right to left) and Visible True only when it is the active panel of its group. Hidden panels keep the site as Parent with Visible False. The Align of a content control is set to None. The dock manager never frees a Control.

The flyout and the drop guides are internal controls above the content, so no extra window is needed. Native presented controls, such as TWebBrowser or natively styled edits, stay above the flyout and the guides.

### Platforms

| Platform | Behaviour |
| --- | --- |
| Windows, macOS | Everything, with floats in borderless windows that draw their own caption and border. |
| Linux (FMXLinux) | Everything but floats: AllowFloating defaults to False there. |
| iOS, Android | AllowFloating is always False. There is no hover, so a tap opens an auto hide flyout. A long press on a caption, a tab or an auto hide tab shows the panel menu, and a drag shows the drop guides only. |

See Floating windows for the limits of every host.

**Properties**

Panels, Images (FMX TCustomImageList, Delphi XE8 or later), SplitterSize (5), MinPanelSize (48), AutoHideDelay (400 ms), AllowFloating (True, always False on iOS and Android), ShowDocumentArea (True), DocumentTabSizing, DocumentCloseButtons, DocumentShowNewButton, DocumentShowListButton, Theme and AccentColor, as described in TsgcVCLDockManager. **Model** and **Controller** are public.

The usual FireMonkey members are also published: **Align** (default Client), Anchors, CanFocus (default True), ClipChildren, ClipParent, Cursor, Enabled, Locked, Height, HitTest, Padding, Opacity, Margins, PopupMenu, Position, Size (10.1 or later), TabOrder, TabStop (10.1 or later), Visible, Width, ParentShowHint and ShowHint (10.1 or later), and the click, enter, exit, key, mouse, paint and resize events.

**Events**

OnPanelClose, OnPanelDock, OnPanelStateChange, OnActivePanelChange, OnActiveDocumentChange, OnRestorePanel and OnNewDocument, as described in TsgcVCLDockManager.

### Keys and focus

The dock manager chains the OnKeyDown and OnFocusChanged events of its owner form, as the command palette does. The chain is inert when another handler is chained after it, and a form whose OnKeyDown is assigned later calls HandleFormKey first. The plain strip keys are sent only while the site has the focus. The focused panel is read from the Focused control of the form on every key, mouse and focus change event. See Keyboard and focus.

### Example

```pascal
uses
  System.Classes, System.SysUtils, System.IOUtils, System.UITypes,
  FMX.Forms, FMX.Memo,
  sgcNavigation_Dock, sgcNavigation_Dock_FMX;

procedure TfrmMain.CreateDocking;
var
  oPanel: TsgcDockPanel;
begin
  FDock := TsgcFMXDockManager.Create(Self);
  FDock.Parent := Self;

  oPanel := FDock.Panels.Add;
  oPanel.Name := 'Explorer';
  oPanel.Caption := 'Explorer';
  oPanel.Control := layExplorer;

  oPanel := FDock.Panels.Add;
  oPanel.Name := 'main.pas';
  oPanel.Caption := 'main.pas';
  oPanel.Kind := dpkDocument;
  oPanel.Control := memMain;

  if TFile.Exists(FLayoutFile) then
    FDock.LoadLayoutFromFile(FLayoutFile);
end;

procedure TfrmMain.FormKeyDown(Sender: TObject; var Key: Word;
  var KeyChar: Char; Shift: TShiftState);
begin
  // OnKeyDown assigned after the dock manager: the dock keys first
  if FDock.HandleFormKey(Key, KeyChar, Shift) then
    Exit;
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
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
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
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |

## Methods

Delphi

```pascal
function HandleFormKey(var Key: Word; var KeyChar: System.WideChar; Shift: TShiftState): Boolean;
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
function CommandCount: Integer;
function GetCommand(aIndex: Integer; var aInfo: TsgcUICommandInfo): Boolean;
function GetCommandImage(aIndex: Integer; out aImage: TsgcUIImage): Boolean;
function ExecuteCommand(aIndex: Integer): Boolean;
procedure UpdateCommands;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall HandleFormKey(unsigned short &Key, System.WideChar &KeyChar, TShiftState Shift);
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
int __fastcall CommandCount();
bool __fastcall GetCommand(int aIndex, TsgcUICommandInfo &aInfo);
bool __fastcall GetCommandImage(int aIndex, TsgcUIImage &aImage);
bool __fastcall ExecuteCommand(int aIndex);
void __fastcall UpdateCommands();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `HandleFormKey` | The dock keys for a form whose OnKeyDown is assigned after the dock manager: call it first in that handler. True when the key was used. |
| `DockPanel` | The operations of the model, see TsgcVCLDockManager. |
| `FloatPanel` | The operations of the model, see TsgcVCLDockManager. |
| `ClosePanel` | The operations of the model, see TsgcVCLDockManager. |
| `ShowPanel` | The operations of the model, see TsgcVCLDockManager. |
| `ActivatePanel` | The operations of the model, see TsgcVCLDockManager. |
| `SaveLayout` | The layout as JSON text, see Layout persistence. |
| `SaveLayoutToStream` | The layout as JSON text, see Layout persistence. |
| `SaveLayoutToFile` | The layout as JSON text, see Layout persistence. |
| `LoadLayout` | Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement. |
| `LoadLayoutFromStream` | Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement. |
| `LoadLayoutFromFile` | Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement. |
| `CommandCount` | IsgcUICommandSource: one "Window" command per panel, for the command palette. |
| `ExecuteCommand` | IsgcUICommandSource: one "Window" command per panel, for the command palette. |
| `UpdateCommands` | IsgcUICommandSource: one "Window" command per panel, for the command palette. |

## Method details

### HandleFormKey

The dock keys for a form whose OnKeyDown is assigned after the dock manager: call it first in that handler. True when the key was used.

```pascal
function HandleFormKey(var Key: Word; var KeyChar: System.WideChar; Shift: TShiftState): Boolean;
```

```cpp
bool __fastcall HandleFormKey(unsigned short &Key, System.WideChar &KeyChar, TShiftState Shift);
```

### DockPanel

The operations of the model, see TsgcVCLDockManager.

```pascal
function DockPanel(aPanel: TsgcDockPanel; aZone: TsgcDockZone; aTarget: TsgcDockPanel = nil): Boolean;
```

```cpp
bool __fastcall DockPanel(TsgcDockPanel * aPanel, TsgcDockZone aZone, TsgcDockPanel * aTarget = nil);
```

### FloatPanel

The operations of the model, see TsgcVCLDockManager.

```pascal
function FloatPanel(aPanel: TsgcDockPanel; aLeft, aTop: Integer): Boolean;
```

```cpp
bool __fastcall FloatPanel(TsgcDockPanel * aPanel, int aLeft, int aTop);
```

### ClosePanel

The operations of the model, see TsgcVCLDockManager.

```pascal
function ClosePanel(aPanel: TsgcDockPanel): Boolean;
```

```cpp
bool __fastcall ClosePanel(TsgcDockPanel * aPanel);
```

### ShowPanel

The operations of the model, see TsgcVCLDockManager.

```pascal
procedure ShowPanel(aPanel: TsgcDockPanel);
```

```cpp
void __fastcall ShowPanel(TsgcDockPanel * aPanel);
```

### ActivatePanel

The operations of the model, see TsgcVCLDockManager.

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

Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement.

```pascal
function LoadLayout(const aJSON: string): Boolean;
```

```cpp
bool __fastcall LoadLayout(const UnicodeString aJSON);
```

### LoadLayoutFromStream

Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement.

```pascal
function LoadLayoutFromStream(aStream: TStream): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromStream(TStream * aStream);
```

### LoadLayoutFromFile

Applies a saved layout. False, and nothing changes, when the text is not a layout. Floats outside the desktop are moved onto it. Without floating (AllowFloating False, iOS, Android) the panels of the saved floats keep their initial placement.

```pascal
function LoadLayoutFromFile(const aFileName: string): Boolean;
```

```cpp
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

### CommandCount

IsgcUICommandSource: one "Window" command per panel, for the command palette.

```pascal
function CommandCount: Integer;
```

```cpp
int __fastcall CommandCount();
```

### ExecuteCommand

IsgcUICommandSource: one "Window" command per panel, for the command palette.

```pascal
function ExecuteCommand(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall ExecuteCommand(int aIndex);
```

### UpdateCommands

IsgcUICommandSource: one "Window" command per panel, for the command palette.

```pascal
procedure UpdateCommands;
```

```cpp
void __fastcall UpdateCommands();
```


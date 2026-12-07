# TsgcFMXNavigationBreadcrumb

unit: sgcNavigation_Tabs_FMX

Add `sgcNavigation_Tabs_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_FMX

**TsgcFMXNavigationBreadcrumb** is the FireMonkey breadcrumb bar, from Delphi XE6 on (SGC_NAVIGATION_FMX), for Windows, macOS, iOS, Android and Linux with FMXLinux. It has the properties and events of TsgcVCLNavigationBreadcrumb on the same TsgcNavigationBreadcrumbModel.

### Differences from the VCL bar

- **NavigationBar** is a TsgcFMXNavigationBar. The segments follow its selected item and refresh on every change of the bar, and the link is cleared when the bar is freed.
- The chevron and overflow lists are FireMonkey popup menus below the button.
- The edit mode (Registered edition) shows an in-place TEdit: Enter commits, Esc or a focus loss cancels. With **EditReadOnly** True the text can be selected and copied but not edited, and Enter or Esc close it without firing OnPathEdit.
- **Images** is a TCustomImageList of FMX.ImgList, Delphi XE8 or later.
- The usual FMX control members are published, with **Align** Top by default.

### Example

```pascal
uses
  System.Classes, FMX.Types,
  sgcNavigation_Model, sgcNavigation_FMX, sgcNavigation_Tabs_FMX;

procedure TfrmMain.CreateBreadcrumb;
begin
  FCrumb := TsgcFMXNavigationBreadcrumb.Create(Self);
  FCrumb.Parent := Self;
  // the segments follow the selected item of the tree and its ancestors
  FCrumb.NavigationBar := FNav;
  FCrumb.OnSegmentClick := OnCrumbSegmentClick;
end;

procedure TfrmMain.OnCrumbSegmentClick(Sender: TObject; aIndex: Integer);
begin
  // the bar already selected the item of the segment
  lblTitle.Text := FNav.Model.ItemPath(FNav.SelectedIndex);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcNavigationBreadcrumbModel (read-only)` | [TsgcNavigationBreadcrumbModel](../types/TsgcNavigationBreadcrumbModel.md) | `__property TsgcNavigationBreadcrumbModel * Model /* read-only */;` | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `Controller: TsgcNavigationBreadcrumbController (read-only)` | [TsgcNavigationBreadcrumbController](../types/TsgcNavigationBreadcrumbController.md) | `__property TsgcNavigationBreadcrumbController * Controller /* read-only */;` | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `InPlaceEdit: TEdit (read-only)` | `TEdit` | `__property TEdit * InPlaceEdit /* read-only */;` |  |
| `Segments: TsgcNavigationBreadcrumbSegments` | [TsgcNavigationBreadcrumbSegments](../types/TsgcNavigationBreadcrumbSegments.md) | `__property TsgcNavigationBreadcrumbSegments * Segments;` | The segments, a collection of TsgcNavigationBreadcrumbSegment: Caption, ImageIndex, Hint, Tag, Name and HasChildren. Segments.AddSegment(aCaption, aHasChildren) adds one and returns it. |
| `Path: string` | `string` | `__property UnicodeString Path;` | The captions joined by PathDelimiter. Setting it splits the text into new segments, empty parts are skipped. Not stored, the Segments are. |
| `PathDelimiter: string` | `string` | `__property UnicodeString PathDelimiter;` | The delimiter of Path, '\' by default. |
| `NavigationBar: TsgcFMXNavigationBar` | [TsgcFMXNavigationBar](../types/TsgcFMXNavigationBar.md) | `__property TsgcFMXNavigationBar * NavigationBar;` | A TsgcVCLNavigationBar. The segments follow its selected item and its ancestors, and the children of a segment are the items one level below it. The link is cleared when the bar is freed. |
| `AutoTruncate: Boolean` | `Boolean` | `__property bool AutoTruncate;` | A click on a segment removes the segments after it, default True. Not used while linked to a bar, where the click selects the item of the segment. |
| `ShowRootIcon: Boolean` | `Boolean` | `__property bool ShowRootIcon;` | The first segment shows its image, or a home glyph when it has none, default True. |
| `EditReadOnly: Boolean` | `Boolean` | `__property bool EditReadOnly;` | When True the edit mode (click on the empty area, F4 or Ctrl+L) still opens so the full path can be selected and copied, but it cannot be edited. Enter or Esc close the editor without firing OnPathEdit. Default False. Registered edition. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the segments. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |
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
| `OnSegmentClick: TsgcNavigationBreadcrumbSegmentEvent` | [TsgcNavigationBreadcrumbSegmentEvent](../types/TsgcNavigationBreadcrumbSegmentEvent.md) | `__property TsgcNavigationBreadcrumbSegmentEvent OnSegmentClick;` | A segment was clicked or activated with Enter. |
| `OnGetChildren: TsgcNavigationBreadcrumbChildrenEvent` | [TsgcNavigationBreadcrumbChildrenEvent](../types/TsgcNavigationBreadcrumbChildrenEvent.md) | `__property TsgcNavigationBreadcrumbChildrenEvent OnGetChildren;` | Fills the list of a chevron. aList is empty, or holds the children of the linked bar with the item index in Objects[]. Add, remove or rename lines. |
| `OnPathEdit: TsgcNavigationBreadcrumbPathEditEvent` | [TsgcNavigationBreadcrumbPathEditEvent](../types/TsgcNavigationBreadcrumbPathEditEvent.md) | `__property TsgcNavigationBreadcrumbPathEditEvent OnPathEdit;` | The user committed a path in the edit mode. Set aAccept to False to refuse it, else the text becomes the Path. Registered edition. |
| `OnListItemClick: TsgcNavigationBreadcrumbListItemEvent` | [TsgcNavigationBreadcrumbListItemEvent](../types/TsgcNavigationBreadcrumbListItemEvent.md) | `__property TsgcNavigationBreadcrumbListItemEvent OnListItemClick;` | An item of a chevron list was picked. |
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
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```


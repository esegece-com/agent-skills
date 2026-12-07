# TsgcVCLNavigationBreadcrumb

unit: sgcNavigation_Tabs_VCL

Add `sgcNavigation_Tabs_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcNavigation_Tabs_VCL

**TsgcVCLNavigationBreadcrumb** is the VCL breadcrumb bar, for Windows, Win32 and Win64, every Delphi version. It owns a TsgcNavigationBreadcrumbModel and its controller. Every segment is a button with an optional icon and a caption, followed by a chevron that lists its children or by a separator. A chevron and the overflow button open a runtime TPopupMenu. Linked to a navigation bar with **NavigationBar**, the segments follow the selected item of the bar and its ancestors. The bar is on the **SGC Navigation** palette page and is aligned to the top by default. See Breadcrumb.

### Example

```pascal
uses
  Classes, Controls, SysUtils,
  sgcNavigation_Breadcrumb, sgcNavigation_Tabs_VCL;

procedure TfrmMain.CreateBreadcrumb;
begin
  FCrumb := TsgcVCLNavigationBreadcrumb.Create(Self);
  FCrumb.Parent := Self;
  FCrumb.Path := 'Projects\sgcUI\Navigation';
  FCrumb.Segments[0].HasChildren := True;
  FCrumb.OnSegmentClick := OnCrumbSegmentClick;
  FCrumb.OnGetChildren := OnCrumbGetChildren;
  FCrumb.OnPathEdit := OnCrumbPathEdit;
end;

procedure TfrmMain.OnCrumbSegmentClick(Sender: TObject; aIndex: Integer);
begin
  // AutoTruncate already removed the segments after aIndex
  OpenFolder(FCrumb.Path);
end;

procedure TfrmMain.OnCrumbGetChildren(Sender: TObject; aSegment: Integer;
  aList: TStrings);
begin
  aList.Add('sgcUI');
  aList.Add('sgcWebSockets');
end;

procedure TfrmMain.OnCrumbPathEdit(Sender: TObject; const aText: string;
  var aAccept: Boolean);
begin
  aAccept := DirectoryExists(aText);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcNavigationBreadcrumbModel (read-only)` | [TsgcNavigationBreadcrumbModel](../types/TsgcNavigationBreadcrumbModel.md) | `__property TsgcNavigationBreadcrumbModel * Model /* read-only */;` | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `Controller: TsgcNavigationBreadcrumbController (read-only)` | [TsgcNavigationBreadcrumbController](../types/TsgcNavigationBreadcrumbController.md) | `__property TsgcNavigationBreadcrumbController * Controller /* read-only */;` | Public. The breadcrumb model, also usable for the headless PNG and SVG output, and the controller with the mouse, keyboard and edit rules. |
| `ListMenu: TPopupMenu (read-only)` | `TPopupMenu` | `__property TPopupMenu * ListMenu /* read-only */;` | Public. The popup menu of the last list and the in-place TEdit of the edit mode, nil until first used. |
| `Editor: TsgcVCLNavigationBreadcrumbEdit (read-only)` | [TsgcVCLNavigationBreadcrumbEdit](../types/TsgcVCLNavigationBreadcrumbEdit.md) | `__property TsgcVCLNavigationBreadcrumbEdit * Editor /* read-only */;` | Public. The popup menu of the last list and the in-place TEdit of the edit mode, nil until first used. |
| `Segments: TsgcNavigationBreadcrumbSegments` | [TsgcNavigationBreadcrumbSegments](../types/TsgcNavigationBreadcrumbSegments.md) | `__property TsgcNavigationBreadcrumbSegments * Segments;` | The segments, a collection of TsgcNavigationBreadcrumbSegment: Caption, ImageIndex, Hint, Tag, Name and HasChildren. Segments.AddSegment(aCaption, aHasChildren) adds one and returns it. |
| `Path: string` | `string` | `__property UnicodeString Path;` | The captions joined by PathDelimiter. Setting it splits the text into new segments, empty parts are skipped. Not stored, the Segments are. |
| `PathDelimiter: string` | `string` | `__property UnicodeString PathDelimiter;` | The delimiter of Path, '\' by default. |
| `NavigationBar: TsgcVCLNavigationBar` | [TsgcVCLNavigationBar](../types/TsgcVCLNavigationBar.md) | `__property TsgcVCLNavigationBar * NavigationBar;` | A TsgcVCLNavigationBar. The segments follow its selected item and its ancestors, and the children of a segment are the items one level below it. The link is cleared when the bar is freed. |
| `AutoTruncate: Boolean` | `Boolean` | `__property bool AutoTruncate;` | A click on a segment removes the segments after it, default True. Not used while linked to a bar, where the click selects the item of the segment. |
| `ShowRootIcon: Boolean` | `Boolean` | `__property bool ShowRootIcon;` | The first segment shows its image, or a home glyph when it has none, default True. |
| `EditReadOnly: Boolean` | `Boolean` | `__property bool EditReadOnly;` | When True the edit mode (click on the empty area, F4 or Ctrl+L) still opens so the full path can be selected and copied, but it cannot be edited. Enter or Esc close the editor without firing OnPathEdit. Default False. Registered edition. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The image list of the ImageIndex of the segments. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | The theme of the bar. AccentColor 0 (default) uses the accent of the theme. |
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
| `OnSegmentClick: TsgcNavigationBreadcrumbSegmentEvent` | [TsgcNavigationBreadcrumbSegmentEvent](../types/TsgcNavigationBreadcrumbSegmentEvent.md) | `__property TsgcNavigationBreadcrumbSegmentEvent OnSegmentClick;` | A segment was clicked or activated with Enter. |
| `OnGetChildren: TsgcNavigationBreadcrumbChildrenEvent` | [TsgcNavigationBreadcrumbChildrenEvent](../types/TsgcNavigationBreadcrumbChildrenEvent.md) | `__property TsgcNavigationBreadcrumbChildrenEvent OnGetChildren;` | Fills the list of a chevron. aList is empty, or holds the children of the linked bar with the item index in Objects[]. Add, remove or rename lines. |
| `OnPathEdit: TsgcNavigationBreadcrumbPathEditEvent` | [TsgcNavigationBreadcrumbPathEditEvent](../types/TsgcNavigationBreadcrumbPathEditEvent.md) | `__property TsgcNavigationBreadcrumbPathEditEvent OnPathEdit;` | The user committed a path in the edit mode. Set aAccept to False to refuse it, else the text becomes the Path. Registered edition. |
| `OnListItemClick: TsgcNavigationBreadcrumbListItemEvent` | [TsgcNavigationBreadcrumbListItemEvent](../types/TsgcNavigationBreadcrumbListItemEvent.md) | `__property TsgcNavigationBreadcrumbListItemEvent OnListItemClick;` | An item of a chevron list was picked. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```


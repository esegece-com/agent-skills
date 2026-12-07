# TsgcVCLAuditTrail

unit: sgcDashboard_Activity_VCL

Add `sgcDashboard_Activity_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity_VCL. **Package:** sgcDashboard (runtime), on the **SGC Dashboard** palette page. .NET: TsgcWinFormsAuditTrail, TsgcWpfAuditTrail and TsgcAvaloniaAuditTrail.

The VCL audit trail, Windows only: the items of a TsgcDashboardActivityModel as table rows, newest first, under a sticky column header, striped, and each row expandable to list its changed fields with the old and the new value. It reads the same model as the activity feed, so one model can feed both.

The audit trail is in every edition of sgcDashboard, Community included.

The control descends from TsgcVCLCustomActivityView like the feed and has every member of TsgcVCLActivityFeed: Model, Title, Images, Compact, GroupByDay, TimeStyle, TimeFormat, DayFormat, RelativeDays, the four filters, AutoLoadOlder, ShowNewItemsHint, AnnounceNew, EmptyText (the localized default is "No audit entries"), Theme, View, SelectedItem, the methods and the click events. It adds the members below.

**Methods**

ExpandAll and CollapseAll show or hide the changed fields of every row. A row with changes has an expander: a click on it toggles the row, Right expands and Left collapses the selected row (mirrored in right to left).

**Events**

OnExpandChange(Sender, aItem) of type TsgcDashboardActivityItemEvent fires when a row is expanded or collapsed. The other events are those of the feed.

### Accessibility

Each row is a list item whose accessible text is the actor, the verb, the object and the time, followed by "1 changed field" or "N changed fields". Each change line reads "Field changed from old to new".

### Example

An audit trail without the Details column, with absolute times and every row expanded:

```pascal
uses
  Classes, Controls, Forms,
  sgcDashboard_Activity, sgcDashboard_ActivityView, sgcDashboard_Activity_VCL;

function CreateAuditTrail(aForm: TForm;
  aModel: TsgcDashboardActivityModel): TsgcVCLAuditTrail;
begin
  Result := TsgcVCLAuditTrail.Create(aForm);
  Result.Parent := aForm;
  Result.Align := alClient;
  Result.Title := 'Audit trail';
  Result.Model := aModel;
  // every column but Details
  Result.Columns := [dacTime, dacActor, dacVerb, dacObject, dacSource,
    dacOutcome];
  // absolute times in one list without day groups
  Result.TimeStyle := dtsAbsolute;
  Result.TimeFormat := 'yyyy-mm-dd hh:nn:ss';
  Result.GroupByDay := False;
  Result.Striped := True;
  // show the before and after values of every row
  Result.ExpandAll;
end;
```

```cpp
#include <vcl.h>
#include "sgcDashboard_Activity.hpp"
#include "sgcDashboard_ActivityView.hpp"
#include "sgcDashboard_Activity_VCL.hpp"

TsgcVCLAuditTrail* CreateAuditTrail(TForm *aForm,
  TsgcDashboardActivityModel *aModel)
{
  TsgcVCLAuditTrail *oAudit = new TsgcVCLAuditTrail(aForm);
  oAudit->Parent = aForm;
  oAudit->Align = alClient;
  oAudit->Title = "Audit trail";
  oAudit->Model = aModel;
  // every column but Details
  oAudit->Columns = TsgcDashboardAuditColumns() << dacTime << dacActor
    << dacVerb << dacObject << dacSource << dacOutcome;
  // absolute times in one list without day groups
  oAudit->TimeStyle = dtsAbsolute;
  oAudit->TimeFormat = "yyyy-mm-dd hh:nn:ss";
  oAudit->GroupByDay = false;
  oAudit->Striped = true;
  // show the before and after values of every row
  oAudit->ExpandAll();
  return oAudit;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](../types/TsgcDashboardActivityModel.md) | `__property TsgcDashboardActivityModel * Model;` |  |
| `Title: string` | `string` | `__property UnicodeString Title;` |  |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |  |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |  |
| `GroupByDay: Boolean` | `Boolean` | `__property bool GroupByDay;` |  |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | `__property TsgcDashboardActivityTimeStyle TimeStyle;` |  |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` |  |
| `DayFormat: string` | `string` | `__property UnicodeString DayFormat;` |  |
| `RelativeDays: Integer` | `Integer` | `__property int RelativeDays;` |  |
| `FilterActorId: string` | `string` | `__property UnicodeString FilterActorId;` |  |
| `FilterVerbs: string` | `string` | `__property UnicodeString FilterVerbs;` |  |
| `FilterObjectType: string` | `string` | `__property UnicodeString FilterObjectType;` |  |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` |  |
| `AutoLoadOlder: Boolean` | `Boolean` | `__property bool AutoLoadOlder;` |  |
| `ShowNewItemsHint: Boolean` | `Boolean` | `__property bool ShowNewItemsHint;` |  |
| `AnnounceNew: Boolean` | `Boolean` | `__property bool AnnounceNew;` |  |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |  |
| `Columns: TsgcDashboardAuditColumns` | `TsgcDashboardAuditColumns` | `__property TsgcDashboardAuditColumns Columns;` | The columns shown, a set of dacTime, dacActor, dacVerb, dacObject, dacSource, dacOutcome and dacDetails. Default all of them. The localized headers are Time, User, Action, Object, Source, Result and Details. |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` | Alternate rows get a tinted background. Default True. |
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
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) | `__property TsgcDashboardActivityViewCore * View /* read-only */;` |  |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | `__property TsgcDashboardActivity * SelectedItem;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemClick;` |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemDblClick;` |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnActorClick;` |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnObjectClick;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) | `__property TsgcDashboardActivityFilterEvent OnFilterItem;` |
| `OnExpandChange: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnExpandChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |

## Methods

Delphi

```pascal
procedure ScrollToItem(aItem: TsgcDashboardActivity);
procedure ScrollToNewest;
procedure ExpandAll;
procedure CollapseAll;
procedure Refresh;
procedure CopyToClipboard;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ScrollToItem(TsgcDashboardActivity * aItem);
void __fastcall ScrollToNewest();
void __fastcall ExpandAll();
void __fastcall CollapseAll();
void __fastcall Refresh();
void __fastcall CopyToClipboard();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```


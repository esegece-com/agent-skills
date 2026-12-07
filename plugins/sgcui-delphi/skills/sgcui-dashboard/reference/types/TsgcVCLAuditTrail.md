# TsgcVCLAuditTrail

kind: class
unit: sgcDashboard_Activity_VCL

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](./TsgcDashboardActivityModel.md) |  |
| `Title: string` | `string` |  |
| `Images: TCustomImageList` | `TCustomImageList` |  |
| `Compact: Boolean` | `Boolean` |  |
| `GroupByDay: Boolean` | `Boolean` |  |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](./TsgcDashboardActivityTimeStyle.md) |  |
| `TimeFormat: string` | `string` |  |
| `DayFormat: string` | `string` |  |
| `RelativeDays: Integer` | `Integer` |  |
| `FilterActorId: string` | `string` |  |
| `FilterVerbs: string` | `string` |  |
| `FilterObjectType: string` | `string` |  |
| `FilterText: string` | `string` |  |
| `AutoLoadOlder: Boolean` | `Boolean` |  |
| `ShowNewItemsHint: Boolean` | `Boolean` |  |
| `AnnounceNew: Boolean` | `Boolean` |  |
| `EmptyText: string` | `string` |  |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |  |
| `Columns: TsgcDashboardAuditColumns` | `TsgcDashboardAuditColumns` | The columns shown, a set of dacTime, dacActor, dacVerb, dacObject, dacSource, dacOutcome and dacDetails. Default all of them. The localized headers are Time, User, Action, Object, Source, Result and Details. |
| `Striped: Boolean` | `Boolean` | Alternate rows get a tinted background. Default True. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `PopupMenu` |  |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](./TsgcDashboardActivityViewCore.md) |  |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](./TsgcDashboardActivity.md) |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type |
| --- | --- |
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](./TsgcDashboardActivityFilterEvent.md) |
| `OnExpandChange: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |

## Methods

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


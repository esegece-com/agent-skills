# TsgcFMXAuditTrail

kind: class
unit: sgcDashboard_Activity_FMX

## Overview

**Unit:** sgcDashboard_Activity_FMX. **Package:** sgcDashboardFMX (runtime), on the **SGC Dashboard** palette page.

The FireMonkey audit trail, available from Delphi XE6. It has the same members as TsgcVCLAuditTrail, Columns, Striped and OnExpandChange included, and paints the same framework neutral view core.

The audit trail is in every edition of sgcDashboard, Community included.

The differences from the VCL control are those of TsgcFMXActivityFeed: a painted scroll bar with a draggable thumb, touch pan, Images from Delphi XE8 and the item tooltip from Delphi 10.1, plus the FireMonkey layout properties (Margins, Position, Size, Opacity).

### Example

The audit entries of one user, without stripes:

```pascal
uses
  System.Classes, FMX.Types, FMX.Controls, FMX.Forms,
  sgcDashboard_Activity, sgcDashboard_ActivityView, sgcDashboard_Activity_FMX;

function CreateAuditTrail(aForm: TForm;
  aModel: TsgcDashboardActivityModel): TsgcFMXAuditTrail;
begin
  Result := TsgcFMXAuditTrail.Create(aForm);
  Result.Parent := aForm;
  Result.Align := TAlignLayout.Client;
  Result.Title := 'Audit trail';
  Result.Model := aModel;
  Result.Columns := [dacTime, dacActor, dacVerb, dacObject, dacOutcome];
  // the entries of one user
  Result.FilterActorId := 'u2';
  Result.Striped := False;
end;
```

```cpp
#include <fmx.h>
#include "sgcDashboard_Activity.hpp"
#include "sgcDashboard_ActivityView.hpp"
#include "sgcDashboard_Activity_FMX.hpp"

TsgcFMXAuditTrail* CreateAuditTrail(TForm *aForm,
  TsgcDashboardActivityModel *aModel)
{
  TsgcFMXAuditTrail *oAudit = new TsgcFMXAuditTrail(aForm);
  oAudit->Parent = aForm;
  oAudit->Align = TAlignLayout::Client;
  oAudit->Title = "Audit trail";
  oAudit->Model = aModel;
  oAudit->Columns = TsgcDashboardAuditColumns() << dacTime << dacActor
    << dacVerb << dacObject << dacOutcome;
  // the entries of one user
  oAudit->FilterActorId = "u2";
  oAudit->Striped = false;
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
| `Enabled: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `Margins` |  |  |
| `Opacity` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `Hint: string` | `string` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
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
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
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
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


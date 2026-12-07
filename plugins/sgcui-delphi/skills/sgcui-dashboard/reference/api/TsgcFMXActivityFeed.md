# TsgcFMXActivityFeed

unit: sgcDashboard_Activity_FMX

Add `sgcDashboard_Activity_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity_FMX. **Package:** sgcDashboardFMX (runtime), on the **SGC Dashboard** palette page.

The FireMonkey activity feed, available from Delphi XE6. It has the same members as TsgcVCLActivityFeed and paints the same framework neutral view core, so a VCL and a FireMonkey feed of the same model show the same lines.

The activity feed is in every edition of sgcDashboard, Community included.

### Differences from the VCL control

- The scroll bar is painted: its thumb is dragged, a click on its track scrolls one page, the wheel scrolls with an animation and a touch pan scrolls.
- **Images** needs Delphi XE8 or later (FMX.ImgList). The tooltip of an item needs Delphi 10.1 or later.
- Besides the members of the feed it publishes Align, Anchors, Enabled, Height, Hint, Margins, Opacity, ParentShowHint, PopupMenu, Position, ShowHint, Size, TabOrder, TabStop, Visible, Width and the usual click, key, mouse and focus events.

The properties (Model, Title, Images, Compact, GroupByDay, TimeStyle, TimeFormat, DayFormat, RelativeDays, FilterActorId, FilterVerbs, FilterObjectType, FilterText, AutoLoadOlder, ShowNewItemsHint, AnnounceNew, EmptyText, Theme, View, SelectedItem), the methods (ScrollToItem, ScrollToNewest, Refresh, CopyToClipboard) and the events (OnItemClick, OnItemDblClick, OnActorClick, OnObjectClick, OnSelectionChange, OnFilterItem) are described in TsgcVCLActivityFeed. The keyboard and mouse work as in the VCL control.

### Example

A compact feed on a FireMonkey form with both times, filtered by a text:

```pascal
uses
  System.Classes, FMX.Types, FMX.Controls, FMX.Forms,
  sgcDashboard_Activity, sgcDashboard_ActivityView, sgcDashboard_Activity_FMX;

function CreateActivityFeed(aForm: TForm;
  aModel: TsgcDashboardActivityModel): TsgcFMXActivityFeed;
begin
  Result := TsgcFMXActivityFeed.Create(aForm);
  Result.Parent := aForm;
  Result.Align := TAlignLayout.Client;
  Result.Title := 'Recent activity';
  Result.Model := aModel;
  // smaller lines, the relative and the absolute time
  Result.Compact := True;
  Result.TimeStyle := dtsBoth;
  // only the items that mention an invoice
  Result.FilterText := 'invoice';
end;
```

```cpp
#include <fmx.h>
#include "sgcDashboard_Activity.hpp"
#include "sgcDashboard_ActivityView.hpp"
#include "sgcDashboard_Activity_FMX.hpp"

TsgcFMXActivityFeed* CreateActivityFeed(TForm *aForm,
  TsgcDashboardActivityModel *aModel)
{
  TsgcFMXActivityFeed *oFeed = new TsgcFMXActivityFeed(aForm);
  oFeed->Parent = aForm;
  oFeed->Align = TAlignLayout::Client;
  oFeed->Title = "Recent activity";
  oFeed->Model = aModel;
  // smaller lines, the relative and the absolute time
  oFeed->Compact = true;
  oFeed->TimeStyle = dtsBoth;
  // only the items that mention an invoice
  oFeed->FilterText = "invoice";
  return oFeed;
}
```

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](../types/TsgcDashboardActivityModel.md) | `__property TsgcDashboardActivityModel * Model;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `GroupByDay: Boolean` | `Boolean` | `__property bool GroupByDay;` |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | `__property TsgcDashboardActivityTimeStyle TimeStyle;` |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` |
| `DayFormat: string` | `string` | `__property UnicodeString DayFormat;` |
| `RelativeDays: Integer` | `Integer` | `__property int RelativeDays;` |
| `FilterActorId: string` | `string` | `__property UnicodeString FilterActorId;` |
| `FilterVerbs: string` | `string` | `__property UnicodeString FilterVerbs;` |
| `FilterObjectType: string` | `string` | `__property UnicodeString FilterObjectType;` |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` |
| `AutoLoadOlder: Boolean` | `Boolean` | `__property bool AutoLoadOlder;` |
| `ShowNewItemsHint: Boolean` | `Boolean` | `__property bool ShowNewItemsHint;` |
| `AnnounceNew: Boolean` | `Boolean` | `__property bool AnnounceNew;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) | `__property TsgcDashboardActivityViewCore * View /* read-only */;` |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | `__property TsgcDashboardActivity * SelectedItem;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemClick;` |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemDblClick;` |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnActorClick;` |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnObjectClick;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) | `__property TsgcDashboardActivityFilterEvent OnFilterItem;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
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
void __fastcall ScrollToItem(TsgcDashboardActivity * aItem);
void __fastcall ScrollToNewest();
void __fastcall ExpandAll();
void __fastcall CollapseAll();
void __fastcall Refresh();
void __fastcall CopyToClipboard();
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```


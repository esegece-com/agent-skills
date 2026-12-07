# TsgcFMXActivityFeed

kind: class
unit: sgcDashboard_Activity_FMX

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

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](./TsgcDashboardActivityModel.md) | The items shown. Several views share one model. |
| `Title: string` | `string` | The accessible name of the list and the print title. |
| `Images: TCustomImageList` | `TCustomImageList` | The icons of IconIndex of an item or of its verb. Without an icon a dot in the verb colour is painted. |
| `Compact: Boolean` | `Boolean` | Smaller lines. Default False. |
| `GroupByDay: Boolean` | `Boolean` | A header line per local day (Today, Yesterday, then the date). Default True. |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](./TsgcDashboardActivityTimeStyle.md) | dtsRelative (default, "5 minutes ago"), dtsAbsolute or dtsBoth. |
| `TimeFormat: string` | `string` | The format of an absolute time. Empty is the short time format inside a day group, and the short date and time without day groups. |
| `DayFormat: string` | `string` | The format of a day header. Empty is the long date format. |
| `RelativeDays: Integer` | `Integer` | Items older than this many days show the absolute time. 0 is always relative. Default 7. |
| `FilterActorId: string` | `string` | Only the items of this actor. Empty shows every actor. |
| `FilterVerbs: string` | `string` | Comma separated verb keys, without case. Empty shows every verb. |
| `FilterObjectType: string` | `string` | Only the items with this ObjectType. |
| `FilterText: string` | `string` | A substring, without case, of the actor name, the verb caption, the object name, the details, the source, the outcome or a changed value. |
| `AutoLoadOlder: Boolean` | `Boolean` | Calls Model.RequestOlder when the "load older" row comes within one view height of the visible area. Default True. |
| `ShowNewItemsHint: Boolean` | `Boolean` | While the user is scrolled down, live items show an "N new items" pill that scrolls to the newest. Default True. |
| `AnnounceNew: Boolean` | `Boolean` | A screen reader reads a new item aloud, politely and at most once every 2 seconds. Default False. |
| `EmptyText: string` | `string` | The text of an empty list. Empty uses the localized "No activity yet", or "No activity matches the filter" when a filter hides every item. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault by default, the application theme. |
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
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](./TsgcDashboardActivityViewCore.md) | Public, read only. The view core: line index, scrolling, painting, hit test and ItemText(aItem). |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](./TsgcDashboardActivity.md) | Public. The selected item, nil when none. |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](./TsgcDashboardActivityItemEvent.md) | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | TNotifyEvent. The selected item changed. |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](./TsgcDashboardActivityFilterEvent.md) | TsgcDashboardActivityFilterEvent(Sender, aItem, var aAccept). Runs after the filter properties for every item they accept; set aAccept to False to hide it. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |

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

| Methods | Description |
| --- | --- |
| `ScrollToItem` | The least scroll that shows the whole item. |
| `ScrollToNewest` | Scrolls to the top, where the newest item is. |
| `ExpandAll` | Shows or hides the changed fields of the rows of an audit trail. |
| `CollapseAll` | Shows or hides the changed fields of the rows of an audit trail. |
| `Refresh` | Rebuilds the line index and the scroll bar and repaints. |
| `CopyToClipboard` | Copies the accessible text of the selected item, as Ctrl+C does. |

## Method details

### ScrollToItem

The least scroll that shows the whole item.

```pascal
procedure ScrollToItem(aItem: TsgcDashboardActivity);
```

```cpp
void __fastcall ScrollToItem(TsgcDashboardActivity * aItem);
```

### ScrollToNewest

Scrolls to the top, where the newest item is.

```pascal
procedure ScrollToNewest;
```

```cpp
void __fastcall ScrollToNewest();
```

### ExpandAll

Shows or hides the changed fields of the rows of an audit trail.

```pascal
procedure ExpandAll;
```

```cpp
void __fastcall ExpandAll();
```

### CollapseAll

Shows or hides the changed fields of the rows of an audit trail.

```pascal
procedure CollapseAll;
```

```cpp
void __fastcall CollapseAll();
```

### Refresh

Rebuilds the line index and the scroll bar and repaints.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

### CopyToClipboard

Copies the accessible text of the selected item, as Ctrl+C does.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```


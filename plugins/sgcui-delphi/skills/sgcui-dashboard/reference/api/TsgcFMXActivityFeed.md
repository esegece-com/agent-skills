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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcDashboardActivityModel` | [TsgcDashboardActivityModel](../types/TsgcDashboardActivityModel.md) | `__property TsgcDashboardActivityModel * Model;` | The items shown. Several views share one model. |
| `Title: string` | `string` | `__property UnicodeString Title;` | The accessible name of the list and the print title. |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` | The icons of IconIndex of an item or of its verb. Without an icon a dot in the verb colour is painted. |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` | Smaller lines. Default False. |
| `GroupByDay: Boolean` | `Boolean` | `__property bool GroupByDay;` | A header line per local day (Today, Yesterday, then the date). Default True. |
| `TimeStyle: TsgcDashboardActivityTimeStyle` | [TsgcDashboardActivityTimeStyle](../types/TsgcDashboardActivityTimeStyle.md) | `__property TsgcDashboardActivityTimeStyle TimeStyle;` | dtsRelative (default, "5 minutes ago"), dtsAbsolute or dtsBoth. |
| `TimeFormat: string` | `string` | `__property UnicodeString TimeFormat;` | The format of an absolute time. Empty is the short time format inside a day group, and the short date and time without day groups. |
| `DayFormat: string` | `string` | `__property UnicodeString DayFormat;` | The format of a day header. Empty is the long date format. |
| `RelativeDays: Integer` | `Integer` | `__property int RelativeDays;` | Items older than this many days show the absolute time. 0 is always relative. Default 7. |
| `FilterActorId: string` | `string` | `__property UnicodeString FilterActorId;` | Only the items of this actor. Empty shows every actor. |
| `FilterVerbs: string` | `string` | `__property UnicodeString FilterVerbs;` | Comma separated verb keys, without case. Empty shows every verb. |
| `FilterObjectType: string` | `string` | `__property UnicodeString FilterObjectType;` | Only the items with this ObjectType. |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` | A substring, without case, of the actor name, the verb caption, the object name, the details, the source, the outcome or a changed value. |
| `AutoLoadOlder: Boolean` | `Boolean` | `__property bool AutoLoadOlder;` | Calls Model.RequestOlder when the "load older" row comes within one view height of the visible area. Default True. |
| `ShowNewItemsHint: Boolean` | `Boolean` | `__property bool ShowNewItemsHint;` | While the user is scrolled down, live items show an "N new items" pill that scrolls to the newest. Default True. |
| `AnnounceNew: Boolean` | `Boolean` | `__property bool AnnounceNew;` | A screen reader reads a new item aloud, politely and at most once every 2 seconds. Default False. |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` | The text of an empty list. Empty uses the localized "No activity yet", or "No activity matches the filter" when a filter hides every item. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault by default, the application theme. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `View: TsgcDashboardActivityViewCore (read-only)` | [TsgcDashboardActivityViewCore](../types/TsgcDashboardActivityViewCore.md) | `__property TsgcDashboardActivityViewCore * View /* read-only */;` | Public, read only. The view core: line index, scrolling, painting, hit test and ItemText(aItem). |
| `SelectedItem: TsgcDashboardActivity` | [TsgcDashboardActivity](../types/TsgcDashboardActivity.md) | `__property TsgcDashboardActivity * SelectedItem;` | Public. The selected item, nil when none. |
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
| `OnItemClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemClick;` | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `OnItemDblClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnItemDblClick;` | TsgcDashboardActivityItemEvent(Sender, aItem). A click on an item, or Enter on the selected item. |
| `OnActorClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnActorClick;` | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `OnObjectClick: TsgcDashboardActivityItemEvent` | [TsgcDashboardActivityItemEvent](../types/TsgcDashboardActivityItemEvent.md) | `__property TsgcDashboardActivityItemEvent OnObjectClick;` | TsgcDashboardActivityItemEvent. A click on the avatar or name of the actor, or on the object name. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | TNotifyEvent. The selected item changed. |
| `OnFilterItem: TsgcDashboardActivityFilterEvent` | [TsgcDashboardActivityFilterEvent](../types/TsgcDashboardActivityFilterEvent.md) | `__property TsgcDashboardActivityFilterEvent OnFilterItem;` | TsgcDashboardActivityFilterEvent(Sender, aItem, var aAccept). Runs after the filter properties for every item they accept; set aAccept to False to hide it. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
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


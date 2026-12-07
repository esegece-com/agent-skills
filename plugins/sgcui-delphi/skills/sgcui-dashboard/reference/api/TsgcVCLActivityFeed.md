# TsgcVCLActivityFeed

unit: sgcDashboard_Activity_VCL

Add `sgcDashboard_Activity_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_Activity_VCL. **Package:** sgcDashboard (runtime), on the **SGC Dashboard** palette page. .NET: TsgcWinFormsActivityFeed, TsgcWpfActivityFeed and TsgcAvaloniaActivityFeed.

The VCL activity feed, Windows only: the items of a TsgcDashboardActivityModel, newest first, grouped by day, each with the avatar of its actor, the verb, the object and a relative time. The list is virtualized: only the visible lines are painted, and a live item is appended without rebuilding the list. See Activity Feed and Audit Trail for day groups, times, filters, paging and accessibility.

The activity feed is in every edition of sgcDashboard, Community included.

The control descends from TsgcVCLCustomActivityView, shared with TsgcVCLAuditTrail. It hosts a framework neutral TsgcDashboardActivityViewCore, which keeps the line index, the scroll position and the selection and paints; the control owns the window, the native vertical scroll bar, a timer for the animated scrolls, the relative times and the automatic paging, and the input. It publishes the properties and events of the tables below plus Align, Anchors, Constraints, Enabled, ParentShowHint, PopupMenu, ShowHint, TabOrder, TabStop (True by default), Visible and the usual click, key, mouse and focus events.

### Mouse and keyboard

A click on an item, its actor or its object selects the item and raises OnItemClick, OnActorClick or OnObjectClick. A click on the "load older" row loads older items, a click on the new items pill scrolls to the newest. Up, Down, PageUp, PageDown, Home and End move the selection, Enter raises OnItemClick and Ctrl+C copies the selected item. With an empty Hint and ShowHint True the tooltip is the text of the item and its details. Right to left layouts are mirrored by the base control.

### Example

A feed on a form that shows the invoices created or updated, with a click handler:

```pascal
uses
  Classes, Controls, Forms, Dialogs,
  sgcDashboard_Activity, sgcDashboard_ActivityView, sgcDashboard_Activity_VCL;

type
  TFeedForm = class(TForm)
  private
    FFeed: TsgcVCLActivityFeed;
    procedure FeedItemClick(Sender: TObject; aItem: TsgcDashboardActivity);
  public
    procedure CreateFeed(aModel: TsgcDashboardActivityModel);
  end;

procedure TFeedForm.CreateFeed(aModel: TsgcDashboardActivityModel);
begin
  FFeed := TsgcVCLActivityFeed.Create(Self);
  FFeed.Parent := Self;
  FFeed.Align := alClient;
  // the accessible name of the list
  FFeed.Title := 'Recent activity';
  FFeed.Model := aModel;
  // relative times for a week, then the date and the time
  FFeed.TimeStyle := dtsRelative;
  FFeed.RelativeDays := 7;
  // only the invoices that were created or updated
  FFeed.FilterObjectType := 'invoice';
  FFeed.FilterVerbs := 'created,updated';
  // a screen reader reads new items aloud
  FFeed.AnnounceNew := True;
  FFeed.OnItemClick := FeedItemClick;
end;

procedure TFeedForm.FeedItemClick(Sender: TObject;
  aItem: TsgcDashboardActivity);
begin
  // "<actor> <verb> <object>, <time>"
  ShowMessage(FFeed.View.ItemText(aItem));
end;
```

```cpp
#include <vcl.h>
#include "sgcDashboard_Activity.hpp"
#include "sgcDashboard_ActivityView.hpp"
#include "sgcDashboard_Activity_VCL.hpp"

class TFeedForm : public TForm
{
private:
  TsgcVCLActivityFeed *FFeed;
  void __fastcall FeedItemClick(TObject *Sender, TsgcDashboardActivity *aItem);
public:
  __fastcall TFeedForm(TComponent *aOwner) : TForm(aOwner, 0) {}
  void CreateFeed(TsgcDashboardActivityModel *aModel);
};

void TFeedForm::CreateFeed(TsgcDashboardActivityModel *aModel)
{
  FFeed = new TsgcVCLActivityFeed(this);
  FFeed->Parent = this;
  FFeed->Align = alClient;
  // the accessible name of the list
  FFeed->Title = "Recent activity";
  FFeed->Model = aModel;
  // relative times for a week, then the date and the time
  FFeed->TimeStyle = dtsRelative;
  FFeed->RelativeDays = 7;
  // only the invoices that were created or updated
  FFeed->FilterObjectType = "invoice";
  FFeed->FilterVerbs = "created,updated";
  // a screen reader reads new items aloud
  FFeed->AnnounceNew = true;
  FFeed->OnItemClick = FeedItemClick;
}

void __fastcall TFeedForm::FeedItemClick(TObject *Sender,
  TsgcDashboardActivity *aItem)
{
  // "<actor> <verb> <object>, <time>"
  ShowMessage(FFeed->View->ItemText(aItem));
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
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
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
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |  |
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


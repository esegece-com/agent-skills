# TsgcVCLKanban

unit: sgcPlanner_Kanban_VCL

Add `sgcPlanner_Kanban_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Kanban_VCL

**TsgcVCLKanban** is the VCL Kanban board, Windows only. It shows the items of a TsgcPlannerData as cards on a board: one column per status, with a count badge, an optional WIP limit and a collapse arrow, and in the Registered edition swimlanes by resource, parent, tag or an event. A card shows its title on several lines, its tags, the initials of its resources, its due date and its progress. The user drags a card to another position, column or lane, and the drop changes the Status and Rank of the item. Summary items and modified occurrences are not shown as cards. With pdoReorder and without pdoMove in DragOptions, a drag only changes the order of the cards of a column. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, DragCursor, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

### VCL drag and drop

The board works with the standard VCL drag and drop. Records dragged from a grid, a list or any other VCL control can be dropped on a column: OnDragOver and OnDragDrop of the board receive them, and DropTargetAt gives the status, the lane and the rank under the mouse. With pdoExternal in DragOptions a card dragged off the board goes on as a VCL drag whose Source is a TsgcPlannerItemDragObject, so any VCL control can accept it. DragMode is not published, because dmAutomatic would start a VCL drag on every click and stop the drag of the cards. See Drag and Drop.

### Example: A WIP limit, lanes by person and a rule for Done

```pascal
uses
  SysUtils, Classes, Dialogs,
  sgcPlanner_Data, sgcPlanner_Kanban, sgcPlanner_Kanban_VCL;

type
  TBoardEvents = class
  public
    procedure CardMoving(Sender: TObject; aItem: TsgcPlannerItem;
      const aToStatus, aToLane: string; var aAccept: Boolean);
    procedure CardMoved(Sender: TObject; aItem: TsgcPlannerItem);
  end;

procedure TBoardEvents.CardMoving(Sender: TObject; aItem: TsgcPlannerItem;
  const aToStatus, aToLane: string; var aAccept: Boolean);
begin
  // only finished work goes to Done
  if (aToStatus = 'done') and (aItem.Progress < 100) then
    aAccept := False;
end;

procedure TBoardEvents.CardMoved(Sender: TObject; aItem: TsgcPlannerItem);
begin
  ShowMessage(Format('%s is now %s', [aItem.Title, aItem.Status]));
end;

procedure SetupBoard(aKanban: TsgcVCLKanban; aEvents: TBoardEvents);
begin
  // one column per status, In progress takes at most 3 cards
  aKanban.ColumnSource := pkcStatuses;
  aKanban.Columns.AddColumn('doing', '', 3);
  aKanban.WIPMode := pwmBlock;
  // one lane per person (Registered edition)
  aKanban.SwimlaneBy := pslResource;
  aKanban.CardOptions.MaxTitleLines := 2;
  aKanban.CardOptions.ShowDueDate := True;
  aKanban.OnCardMoving := aEvents.CardMoving;
  aKanban.OnCardMoved := aEvents.CardMoved;
end;
```

C++Builder: The same rule in C++Builder:

```cpp
#include <vcl.h>
#include "sgcPlanner_Data.hpp"
#include "sgcPlanner_Kanban.hpp"
#include "sgcPlanner_Kanban_VCL.hpp"

class TBoardHandler : public TObject
{
public:
  void __fastcall CardMoving(TObject *Sender, TsgcPlannerItem *aItem,
    const String aToStatus, const String aToLane, bool &aAccept);
};

void __fastcall TBoardHandler::CardMoving(TObject *Sender,
  TsgcPlannerItem *aItem, const String aToStatus, const String aToLane,
  bool &aAccept)
{
  // only finished work goes to Done
  if (aToStatus == "done" && aItem->Progress < 100)
    aAccept = false;
}

void __fastcall SetupBoard(TsgcVCLKanban *Kanban, TBoardHandler *Handler)
{
  // In progress takes at most 3 cards; AddColumn has no default arguments
  Kanban->Columns->AddColumn("doing", "", 3);
  Kanban->WIPMode = pwmBlock;
  Kanban->SwimlaneBy = pslResource;
  Kanban->OnCardMoving = Handler->CardMoving;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KanbanView: TsgcPlannerKanbanView (read-only)` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | `__property TsgcPlannerKanbanView * KanbanView /* read-only */;` | Public, read only. The view model, with the columns, lanes and cards. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` | bsSingle (default) draws a 1 px frame in the Border colour of the theme (in high contrast the window text colour), not the Windows 3D edge. bsNone draws no frame. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Turns off every drag and the Delete key. Default False. |
| `InplaceEdit: Boolean` | `Boolean` | `__property bool InplaceEdit;` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` | `__property TsgcPlannerDragOptions DragOptions;` | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink, pdoReorder and pdoExternal. Default all of them except pdoExternal. With pdoExternal a card dragged off the board goes on as a VCL drag. See Drag and Drop. |
| `SyncSelection: Boolean` | `Boolean` | `__property bool SyncSelection;` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `ColumnSource: TsgcPlannerKanbanColumnSource` | [TsgcPlannerKanbanColumnSource](../types/TsgcPlannerKanbanColumnSource.md) | `__property TsgcPlannerKanbanColumnSource ColumnSource;` | pkcStatuses (default) shows one column per status of the data, pkcList shows the Columns collection only. |
| `Columns: TsgcPlannerKanbanColumns` | [TsgcPlannerKanbanColumns](../types/TsgcPlannerKanbanColumns.md) | `__property TsgcPlannerKanbanColumns * Columns;` | The columns: StatusId, Caption and Color (empty or 0 take the status), WIPLimit (0 none), Collapsed and Width (0 default). With pkcStatuses an entry only adds settings to the column of its status. AddColumn(aStatusId, aCaption = '', aWIPLimit = 0) and Find(aStatusId). |
| `ShowUnknownColumn: Boolean` | `Boolean` | `__property bool ShowUnknownColumn;` | Shows an Other column for the cards whose status has no column. Default True. A card cannot be dropped on it. |
| `SwimlaneBy: TsgcPlannerSwimlaneBy` | [TsgcPlannerSwimlaneBy](../types/TsgcPlannerSwimlaneBy.md) | `__property TsgcPlannerSwimlaneBy SwimlaneBy;` | pslNone (default), pslResource (a lane per resource, a drop on another lane replaces the first resource), pslParent (a lane per parent, a drop sets ParentId), pslTag (a lane per tag) or pslEvent (OnGetSwimlane gives the lane). Registered edition. |
| `WIPMode: TsgcPlannerWIPMode` | [TsgcPlannerWIPMode](../types/TsgcPlannerWIPMode.md) | `__property TsgcPlannerWIPMode WIPMode;` | pwmWarn (default) only colours the count badge of a column at or over its WIPLimit, pwmBlock also refuses a card that would pass the limit. Reordering inside a column is always allowed. Registered edition. |
| `CardOptions: TsgcPlannerKanbanCardOptions` | [TsgcPlannerKanbanCardOptions](../types/TsgcPlannerKanbanCardOptions.md) | `__property TsgcPlannerKanbanCardOptions * CardOptions;` | ShowTags, ShowAssignees, ShowDueDate and ShowProgress (default True) and MaxTitleLines. The due date is the Finish of the item, shown in red when it has passed and the card is not complete. The card title wraps only between words: a word wider than the card is cut with an ellipsis on its own line, the next word starts the next line, and MaxTitleLines still limits the number of lines. |
| `SmartPasteBusy: Boolean (read-only)` | `Boolean` | `__property bool SmartPasteBusy /* read-only */;` |  |
| `SmartPasteLastError: string (read-only)` | `string` | `__property UnicodeString SmartPasteLastError /* read-only */;` |  |
| `View: TsgcPlannerView (read-only)` | [TsgcPlannerView](../types/TsgcPlannerView.md) | `__property TsgcPlannerView * View /* read-only */;` | Public, read only. The view model the control hosts. |
| `Editor: TEdit (read-only)` | `TEdit` | `__property TEdit * Editor /* read-only */;` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `AIProvider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * AIProvider;` |  |
| `SmartPasteShortcut: Boolean` | `Boolean` | `__property bool SmartPasteShortcut;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnItemClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemClick;` | A click or a double click on an item: aItem. |
| `OnItemDblClick: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnItemDblClick;` | A click or a double click on an item: aItem. |
| `OnBeginEdit: TsgcPlannerItemBeginEditEvent` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | `__property TsgcPlannerItemBeginEditEvent OnBeginEdit;` | The in place editor is about to open on aItem. Set var aAllow to False to refuse the edit. |
| `OnEndEdit: TsgcPlannerItemEndEditEvent` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | `__property TsgcPlannerItemEndEditEvent OnEndEdit;` | The in place edit of aItem was accepted: var aText is the new title and can be changed, set var aAccept to False to keep the old title. |
| `OnItemDelete: TsgcPlannerItemAcceptEvent` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | `__property TsgcPlannerItemAcceptEvent OnItemDelete;` | The Delete key on the selected item: aItem and var aAccept. Set aAccept to False to keep the item. A deleted item takes its links with it, and its children move to its parent. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | The selected item changed, in this control or, with SyncSelection, in another view of the same data. |
| `OnCardMoving: TsgcPlannerKanbanCardMovingEvent` | [TsgcPlannerKanbanCardMovingEvent](../types/TsgcPlannerKanbanCardMovingEvent.md) | `__property TsgcPlannerKanbanCardMovingEvent OnCardMoving;` | Before a drop: aItem, aToStatus, aToLane and var aAccept. It is raised before OnItemChanging of the data. |
| `OnCardMoved: TsgcPlannerItemEvent` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | `__property TsgcPlannerItemEvent OnCardMoved;` | After a drop was committed: aItem with its new status and rank. |
| `OnGetSwimlane: TsgcPlannerKanbanSwimlaneEvent` | [TsgcPlannerKanbanSwimlaneEvent](../types/TsgcPlannerKanbanSwimlaneEvent.md) | `__property TsgcPlannerKanbanSwimlaneEvent OnGetSwimlane;` | With pslEvent: aItem and var aKey and aCaption, the lane of the card. |
| `OnColumnCollapse: TsgcPlannerKanbanColumnEvent` | [TsgcPlannerKanbanColumnEvent](../types/TsgcPlannerKanbanColumnEvent.md) | `__property TsgcPlannerKanbanColumnEvent OnColumnCollapse;` | A column was folded or opened: aStatusId and aCollapsed. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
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
| `OnSmartPaste: TsgcPlannerSmartPasteEvent` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | `__property TsgcPlannerSmartPasteEvent OnSmartPaste;` |  |

## Methods

Delphi

```pascal
function CollapseColumn(const aStatusId: string): Boolean;
function ExpandColumn(const aStatusId: string): Boolean;
function SelectNextCard(aKey: Word): Boolean;
procedure UpdateScrollBars;
function ItemAt(X, Y: Integer): TsgcPlannerItem;
function ScrollToItem(const aId: string): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
function SmartPaste(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
function SmartPasteAsync(const aText: string; aTarget: TsgcPlannerSmartPasteTarget = pspAuto): Boolean;
procedure SmartPasteUndo;
function SmartPasteCanUndo: Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
bool __fastcall CollapseColumn(const UnicodeString aStatusId);
bool __fastcall ExpandColumn(const UnicodeString aStatusId);
bool __fastcall SelectNextCard(unsigned short aKey);
void __fastcall UpdateScrollBars();
TsgcPlannerItem * __fastcall ItemAt(int X, int Y);
bool __fastcall ScrollToItem(const UnicodeString aId);
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
bool __fastcall SmartPaste(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
bool __fastcall SmartPasteAsync(const UnicodeString aText, TsgcPlannerSmartPasteTarget aTarget = pspAuto);
void __fastcall SmartPasteUndo();
bool __fastcall SmartPasteCanUndo();
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `CollapseColumn` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `ExpandColumn` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `SelectNextCard` | Moves the selection with a key code: the arrows move through the cards, the columns and the lanes, Home and End go to the first and the last card. |
| `ItemAt` | The item under a point of the control, nil when there is none. |
| `ScrollToItem` | Scrolls until the item is visible. False when the item is not shown. |
| `SaveToPNG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `SaveToSVG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `CreatePrintSource` | Returns a new page source (TsgcPlannerPrintSource) with the current content of the board, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the board. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the board and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |

## Method details

### CollapseColumn

Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header.

```pascal
function CollapseColumn(const aStatusId: string): Boolean;
```

```cpp
bool __fastcall CollapseColumn(const UnicodeString aStatusId);
```

**Returns:** Boolean

### ExpandColumn

Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header.

```pascal
function ExpandColumn(const aStatusId: string): Boolean;
```

```cpp
bool __fastcall ExpandColumn(const UnicodeString aStatusId);
```

**Returns:** Boolean

### SelectNextCard

Moves the selection with a key code: the arrows move through the cards, the columns and the lanes, Home and End go to the first and the last card.

```pascal
function SelectNextCard(aKey: Word): Boolean;
```

```cpp
bool __fastcall SelectNextCard(unsigned short aKey);
```

**Returns:** Boolean

### ItemAt

The item under a point of the control, nil when there is none.

```pascal
function ItemAt(X, Y: Integer): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall ItemAt(int X, int Y);
```

**Returns:** TsgcPlannerItem

### ScrollToItem

Scrolls until the item is visible. False when the item is not shown.

```pascal
function ScrollToItem(const aId: string): Boolean;
```

```cpp
bool __fastcall ScrollToItem(const UnicodeString aId);
```

**Returns:** Boolean

### SaveToPNG

The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out.

```pascal
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
```

```cpp
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
```

### SaveToSVG

The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out.

```pascal
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 0);
```

```cpp
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 0);
```

### CreatePrintSource

Returns a new page source (TsgcPlannerPrintSource) with the current content of the board, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the board. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the board and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```


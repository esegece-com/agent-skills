# TsgcFMXKanban

unit: sgcPlanner_Kanban_FMX

Add `sgcPlanner_Kanban_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Kanban_FMX

**TsgcFMXKanban** is the FireMonkey Kanban board, from Delphi XE6 on (SGC_PLANNER_FMX). It has the same board, properties, methods and events as TsgcVCLKanban. It draws its own scroll bars and takes touch input as mouse input, so a finger drags a card. It inherits from TsgcUIFMXControl and publishes the usual FireMonkey layout properties and events.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

### Example: A fixed list of columns and a folded Done column

```pascal
uses
  System.SysUtils, System.Classes, FMX.Types, FMX.Controls,
  sgcPlanner_Data, sgcPlanner_Kanban, sgcPlanner_Kanban_FMX;

procedure SetupBoard(aKanban: TsgcFMXKanban; aData: TsgcPlannerData);
begin
  aKanban.Align := TAlignLayout.Client;
  aKanban.Data := aData;
  // a fixed list of columns instead of the statuses
  aKanban.ColumnSource := pkcList;
  aKanban.Columns.Clear;
  aKanban.Columns.AddColumn('todo', 'Backlog');
  aKanban.Columns.AddColumn('doing', 'This week', 5);
  aKanban.Columns.AddColumn('done', 'Shipped');
  aKanban.ShowUnknownColumn := False;
  aKanban.CardOptions.ShowTags := True;
  // start with Shipped folded into a rail
  aKanban.CollapseColumn('done');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KanbanView: TsgcPlannerKanbanView (read-only)` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | `__property TsgcPlannerKanbanView * KanbanView /* read-only */;` | Public, read only. The view model, with the columns, lanes and cards. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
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
| `Data: TsgcPlannerData` | [TsgcPlannerData](../types/TsgcPlannerData.md) | `__property TsgcPlannerData * Data;` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `Colors: TsgcPlannerViewColors` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | `__property TsgcPlannerViewColors * Colors;` | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` | Turns off every drag and the Delete key. Default False. |
| `InplaceEdit: Boolean` | `Boolean` | `__property bool InplaceEdit;` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `DragOptions: TsgcPlannerDragOptions` | `TsgcPlannerDragOptions` | `__property TsgcPlannerDragOptions DragOptions;` | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink and pdoReorder. Default all of them. |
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
| `BarVisibleV: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleV /* read-only */;` |  |
| `BarVisibleH: Boolean (read-only)` | `Boolean` | `__property bool BarVisibleH /* read-only */;` |  |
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
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |
| `OnSmartPaste: TsgcPlannerSmartPasteEvent` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | `__property TsgcPlannerSmartPasteEvent OnSmartPaste;` |  |

## Methods

Delphi

```pascal
function CollapseColumn(const aStatusId: string): Boolean;
function ExpandColumn(const aStatusId: string): Boolean;
function SelectNextCard(aKey: Word): Boolean;
procedure UpdateScrollBars;
function BarRect(aVertical: Boolean): TRectF;
function ThumbRect(aVertical: Boolean): TRectF;
function BarPartAt(X, Y: Single): TsgcPlannerBarPart;
function ItemAt(X, Y: Single): TsgcPlannerItem;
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
bool __fastcall CollapseColumn(const UnicodeString aStatusId);
bool __fastcall ExpandColumn(const UnicodeString aStatusId);
bool __fastcall SelectNextCard(unsigned short aKey);
void __fastcall UpdateScrollBars();
TRectF __fastcall BarRect(bool aVertical);
TRectF __fastcall ThumbRect(bool aVertical);
TsgcPlannerBarPart __fastcall BarPartAt(float X, float Y);
TsgcPlannerItem * __fastcall ItemAt(float X, float Y);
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
| `CollapseColumn` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `ExpandColumn` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `SelectNextCard` | Moves the selection with a key code: the arrows move through the cards, the columns and the lanes, Home and End go to the first and the last card. |
| `ItemAt` | The item under a point of the control, nil when there is none. |
| `ScrollToItem` | Scrolls until the item is visible. False when the item is not shown. |
| `SaveToPNG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `SaveToSVG` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `CreatePrintSource` | Returns a new page source (TsgcPlannerPrintSource) with the current content of the board, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the board on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the board: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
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
function ItemAt(X, Y: Single): TsgcPlannerItem;
```

```cpp
TsgcPlannerItem * __fastcall ItemAt(float X, float Y);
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

Prints the board on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the board: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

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


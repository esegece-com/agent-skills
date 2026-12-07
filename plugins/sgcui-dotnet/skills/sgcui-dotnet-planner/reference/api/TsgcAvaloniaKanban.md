# TsgcAvaloniaKanban

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.Avalonia
host: Avalonia
delphi: TsgcVCLKanban, TsgcFMXKanban (unit sgcPlanner_Kanban_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPlanner_Kanban_VCL

**TsgcVCLKanban** is the VCL Kanban board, Windows only. It shows the items of a TsgcPlannerData as cards on a board: one column per status, with a count badge, an optional WIP limit and a collapse arrow, and in the Registered edition swimlanes by resource, parent, tag or an event. A card shows its title on several lines, its tags, the initials of its resources, its due date and its progress. The user drags a card to another position, column or lane, and the drop changes the Status and Rank of the item. Summary items and modified occurrences are not shown as cards. With pdoReorder and without pdoMove in DragOptions, a drag only changes the order of the cards of a column. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, DragCursor, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### In place editing

With InplaceEdit set to True, F2 on the selected item, or an item just created by a drag, opens an editor over its title. OnBeginEdit can refuse the edit and OnEndEdit can change or reject the new title. See In Place Editing.

### VCL drag and drop

The board works with the standard VCL drag and drop. Records dragged from a grid, a list or any other VCL control can be dropped on a column: OnDragOver and OnDragDrop of the board receive them, and DropTargetAt gives the status, the lane and the rank under the mouse. With pdoExternal in DragOptions a card dragged off the board goes on as a VCL drag whose Source is a TsgcPlannerItemDragObject, so any VCL control can accept it. DragMode is not published, because dmAutomatic would start a VCL drag on every click and stop the drag of the cards. See Drag and Drop.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaKanban x:Name="AvaloniaKanban1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DependenciesSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `ItemsWriteBackProperty` | `bool` | `TsgcPlannerAvaloniaView` |
| `ResourcesSourceProperty` | `IEnumerable` | `TsgcPlannerAvaloniaView` |
| `SelectedItemProperty` | `object` | `TsgcPlannerAvaloniaView` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | |
| `TsgcPlannerKanbanCardOptions CardOptions { get; set; }` | [TsgcPlannerKanbanCardOptions](../types/TsgcPlannerKanbanCardOptions.md) | ShowTags, ShowAssignees, ShowDueDate and ShowProgress (default True) and MaxTitleLines. The due date is the Finish of the item, shown in red when it has passed and the card is not complete. The card title wraps only between words: a word wider than the card is cut with an ellipsis on its own line, the next word starts the next line, and MaxTitleLines still limits the number of lines. |
| `bool ClockRunning { get; }` | `bool` | |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) | Overrides of the theme colours: Background, Surface, Border, Grid, HeaderBackground, HeaderText, Text, TextMuted, Accent, Selection, NonWorking, NowLine, Critical and Ghost. 0 (default) keeps the colour of the theme. |
| `TsgcPlannerKanbanColumnSource ColumnSource { get; set; }` | [TsgcPlannerKanbanColumnSource](../types/TsgcPlannerKanbanColumnSource.md) | pkcStatuses (default) shows one column per status of the data, pkcList shows the Columns collection only. |
| `TsgcPlannerKanbanColumns Columns { get; set; }` | [TsgcPlannerKanbanColumns](../types/TsgcPlannerKanbanColumns.md) | The columns: StatusId, Caption and Color (empty or 0 take the status), WIPLimit (0 none), Collapsed and Width (0 default). With pkcStatuses an entry only adds settings to the column of its status. AddColumn(aStatusId, aCaption = '', aWIPLimit = 0) and Find(aStatusId). |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) | |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` | The data the control shows. Several controls can share one data object. When it is nil the control uses an internal data object of its own. |
| `IEnumerable DependenciesSource { get; set; }` | `IEnumerable` | |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) | |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) | The drags the user may do: pdoCreate, pdoMove, pdoResize, pdoProgress, pdoLink, pdoReorder and pdoExternal. Default all of them except pdoExternal. With pdoExternal a card dragged off the board goes on as a VCL drag. See Drag and Drop. |
| `TextBox Editor { get; }` | `TextBox` | |
| `uint FrameCount { get; }` | `uint` | |
| `bool InplaceEdit { get; set; }` | `bool` | F2 on the selected item, or an item just created by a drag, opens an editor over the title of the item. Enter accepts and Esc cancels. Default False. See In Place Editing. |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) | |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) | |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `bool ItemsWriteBack { get; set; }` | `bool` | |
| `TsgcPlannerKanbanView KanbanView { get; }` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) | Public, read only. The view model, with the columns, lanes and cards. |
| `int MaxFPS { get; set; }` | `int` | The highest number of frames per second the control draws. |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) | The in place editor is about to open on aItem. Set var aAllow to False to refuse the edit. |
| `TsgcPlannerItemEvent OnCardMoved { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | After a drop was committed: aItem with its new status and rank. |
| `TsgcPlannerKanbanCardMovingEvent OnCardMoving { get; set; }` | [TsgcPlannerKanbanCardMovingEvent](../types/TsgcPlannerKanbanCardMovingEvent.md) | Before a drop: aItem, aToStatus, aToLane and var aAccept. It is raised before OnItemChanging of the data. |
| `TsgcPlannerKanbanColumnEvent OnColumnCollapse { get; set; }` | [TsgcPlannerKanbanColumnEvent](../types/TsgcPlannerKanbanColumnEvent.md) | A column was folded or opened: aStatusId and aCollapsed. |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) | The in place edit of aItem was accepted: var aText is the new title and can be changed, set var aAccept to False to keep the old title. |
| `TsgcPlannerKanbanSwimlaneEvent OnGetSwimlane { get; set; }` | [TsgcPlannerKanbanSwimlaneEvent](../types/TsgcPlannerKanbanSwimlaneEvent.md) | With pslEvent: aItem and var aKey and aCaption, the lane of the card. |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) | A click or a double click on an item: aItem. |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) | The Delete key on the selected item: aItem and var aAccept. Set aAccept to False to keep the item. A deleted item takes its links with it, and its children move to its parent. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The selected item changed, in this control or, with SyncSelection, in another view of the same data. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `bool ReadOnly { get; set; }` | `bool` | Turns off every drag and the Delete key. Default False. |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) | |
| `IEnumerable ResourcesSource { get; set; }` | `IEnumerable` | |
| `object SelectedItem { get; set; }` | `object` | |
| `bool ShowUnknownColumn { get; set; }` | `bool` | Shows an Other column for the cards whose status has no column. Default True. A card cannot be dropped on it. |
| `bool SmartPasteBusy { get; }` | `bool` | |
| `bool SmartPasteCanUndo { get; }` | `bool` | |
| `string SmartPasteLastError { get; }` | `string` | |
| `bool SmartPasteShortcut { get; set; }` | `bool` | |
| `TsgcPlannerSwimlaneBy SwimlaneBy { get; set; }` | [TsgcPlannerSwimlaneBy](../types/TsgcPlannerSwimlaneBy.md) | pslNone (default), pslResource (a lane per resource, a drop on another lane replaces the first resource), pslParent (a lane per parent, a drop sets ParentId), pslTag (a lane per tag) or pslEvent (OnGetSwimlane gives the lane). Registered edition. |
| `bool SyncSelection { get; set; }` | `bool` | Shares the selection with the other views of the same data, through SelectedId of the data. Default True. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. utCustom starts from the light colours. |
| `TsgcPlannerView View { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) | Public, read only. The view model the control hosts. |
| `TsgcPlannerWIPMode WIPMode { get; set; }` | [TsgcPlannerWIPMode](../types/TsgcPlannerWIPMode.md) | pwmWarn (default) only colours the count badge of a column at or over its WIPLimit, pwmBlock also refuses a card that would pass the limit. Reordering inside a column is always allowed. Registered edition. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `bool CollapseColumn(string aStatusId)` | `bool` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcPlannerPrintSource) with the current content of the board, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `void Dispose()` | `void` | |
| `bool ExpandColumn(string aStatusId)` | `bool` | Folds a column into a narrow rail or opens it again. The user clicks the arrow in the header. |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `TsgcPlannerItem ItemAt(double aX, double aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) | The item under a point of the control, nil when there is none. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the board. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` | The view as an image, the same image as a TsgcPlannerRenderer with the same data, options, size and scale. The size is in DIPs, 0 is the client size, and a scale of 0 is the scale of the control. The scroll position is kept. The scroll bars, the drag preview and the drop marks are left out. |
| `bool ScrollToItem(string aId)` | `bool` | Scrolls until the item is visible. False when the item is not shown. |
| `bool SelectNextCard(ushort aKey)` | `bool` | Moves the selection with a key code: the arrows move through the cards, the columns and the lanes, Home and End go to the first and the last card. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the board and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` | |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` | |
| `void SmartPasteUndo()` | `void` | |
| `void UpdateScrollBars()` | `void` | |


# TsgcWinFormsKanban

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.WinForms
host: WinForms
delphi: TsgcVCLKanban, TsgcFMXKanban (unit sgcPlanner_Kanban_VCL)

Add `using esegece.sgcPlanner;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIAIProvider AIProvider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` |
| `TsgcPlannerKanbanCardOptions CardOptions { get; set; }` | [TsgcPlannerKanbanCardOptions](../types/TsgcPlannerKanbanCardOptions.md) |
| `TsgcPlannerViewColors Colors { get; set; }` | [TsgcPlannerViewColors](../types/TsgcPlannerViewColors.md) |
| `TsgcPlannerKanbanColumnSource ColumnSource { get; set; }` | [TsgcPlannerKanbanColumnSource](../types/TsgcPlannerKanbanColumnSource.md) |
| `TsgcPlannerKanbanColumns Columns { get; set; }` | [TsgcPlannerKanbanColumns](../types/TsgcPlannerKanbanColumns.md) |
| `TsgcPlannerCursor CursorKind { get; }` | [TsgcPlannerCursor](../types/TsgcPlannerCursor.md) |
| `TsgcPlannerData Data { get; set; }` | `TsgcPlannerData` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `string DependenciesDataMember { get; set; }` | `string` |
| `object DependenciesDataSource { get; set; }` | `object` |
| `TsgcPlannerSourceDependencyFields DependencyFields { get; set; }` | [TsgcPlannerSourceDependencyFields](../types/TsgcPlannerSourceDependencyFields.md) |
| `TsgcPlannerDragOptions DragOptions { get; set; }` | [TsgcPlannerDragOptions](../types/TsgcPlannerDragOptions.md) |
| `TextBox Editor { get; }` | `TextBox` |
| `uint FrameCount { get; }` | `uint` |
| `bool InplaceEdit { get; set; }` | `bool` |
| `TsgcPlannerSourceItemFields ItemFields { get; set; }` | [TsgcPlannerSourceItemFields](../types/TsgcPlannerSourceItemFields.md) |
| `TsgcPlannerSource_Items ItemsBinding { get; }` | [TsgcPlannerSource_Items](../types/TsgcPlannerSource_Items.md) |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `TsgcPlannerKanbanView KanbanView { get; }` | [TsgcPlannerKanbanView](../types/TsgcPlannerKanbanView.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcPlannerItemBeginEditEvent OnBeginEdit { get; set; }` | [TsgcPlannerItemBeginEditEvent](../types/TsgcPlannerItemBeginEditEvent.md) |
| `TsgcPlannerItemEvent OnCardMoved { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerKanbanCardMovingEvent OnCardMoving { get; set; }` | [TsgcPlannerKanbanCardMovingEvent](../types/TsgcPlannerKanbanCardMovingEvent.md) |
| `TsgcPlannerKanbanColumnEvent OnColumnCollapse { get; set; }` | [TsgcPlannerKanbanColumnEvent](../types/TsgcPlannerKanbanColumnEvent.md) |
| `TsgcPlannerItemEndEditEvent OnEndEdit { get; set; }` | [TsgcPlannerItemEndEditEvent](../types/TsgcPlannerItemEndEditEvent.md) |
| `TsgcPlannerKanbanSwimlaneEvent OnGetSwimlane { get; set; }` | [TsgcPlannerKanbanSwimlaneEvent](../types/TsgcPlannerKanbanSwimlaneEvent.md) |
| `TsgcPlannerItemEvent OnItemClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemEvent OnItemDblClick { get; set; }` | [TsgcPlannerItemEvent](../types/TsgcPlannerItemEvent.md) |
| `TsgcPlannerItemAcceptEvent OnItemDelete { get; set; }` | [TsgcPlannerItemAcceptEvent](../types/TsgcPlannerItemAcceptEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcPlannerSourceResourceFields ResourceFields { get; set; }` | [TsgcPlannerSourceResourceFields](../types/TsgcPlannerSourceResourceFields.md) |
| `string ResourcesDataMember { get; set; }` | `string` |
| `object ResourcesDataSource { get; set; }` | `object` |
| `object SelectedItem { get; set; }` | `object` |
| `bool ShowUnknownColumn { get; set; }` | `bool` |
| `bool SmartPasteBusy { get; }` | `bool` |
| `bool SmartPasteCanUndo { get; }` | `bool` |
| `string SmartPasteLastError { get; }` | `string` |
| `bool SmartPasteShortcut { get; set; }` | `bool` |
| `TsgcPlannerSwimlaneBy SwimlaneBy { get; set; }` | [TsgcPlannerSwimlaneBy](../types/TsgcPlannerSwimlaneBy.md) |
| `bool SyncSelection { get; set; }` | `bool` |
| `bool TabStop { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPlannerView View { get; }` | [TsgcPlannerView](../types/TsgcPlannerView.md) |
| `TsgcPlannerWIPMode WIPMode { get; set; }` | [TsgcPlannerWIPMode](../types/TsgcPlannerWIPMode.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSmartPaste` | [TsgcPlannerSmartPasteEvent](../types/TsgcPlannerSmartPasteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool CollapseColumn(string aStatusId)` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `bool ExpandColumn(string aStatusId)` | `bool` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcPlannerItem ItemAt(int aX, int aY)` | [TsgcPlannerItem](../types/TsgcPlannerItem.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool ScrollToItem(string aId)` | `bool` |
| `bool SelectNextCard(ushort aKey)` | `bool` |
| `bool ShowPrintPreview()` | `bool` |
| `bool SmartPaste(string aText, TsgcPlannerSmartPasteTarget aTarget)` | `bool` |
| `Task<bool> SmartPasteAsync(string aText, TsgcPlannerSmartPasteTarget aTarget, CancellationToken aToken)` | `Task<bool>` |
| `void SmartPasteUndo()` | `void` |
| `void UpdateScrollBars()` | `void` |


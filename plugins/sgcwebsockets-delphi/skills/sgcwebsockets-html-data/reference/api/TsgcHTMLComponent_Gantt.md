# TsgcHTMLComponent_Gantt

unit: sgcHTML_Component_Gantt
Edition: All-Access

Add `sgcHTML_Component_Gantt` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Tasks: TsgcHTMLGanttTasks` | [TsgcHTMLGanttTasks](../types/TsgcHTMLGanttTasks.md) | `__property TsgcHTMLGanttTasks * Tasks;` |
| `GanttID: string` | `string` | `__property UnicodeString GanttID;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `ShowDependencies: Boolean` | `Boolean` | `__property bool ShowDependencies;` |
| `ShowToday: Boolean` | `Boolean` | `__property bool ShowToday;` |
| `ShowGrid: Boolean` | `Boolean` | `__property bool ShowGrid;` |
| `ShowProgress: Boolean` | `Boolean` | `__property bool ShowProgress;` |
| `Draggable: Boolean` | `Boolean` | `__property bool Draggable;` |
| `Resizable: Boolean` | `Boolean` | `__property bool Resizable;` |
| `Zoom: TsgcHTMLGanttZoom` | [TsgcHTMLGanttZoom](../types/TsgcHTMLGanttZoom.md) | `__property TsgcHTMLGanttZoom Zoom;` |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnTaskMoved: TsgcHTMLGanttTaskMovedEvent` | [TsgcHTMLGanttTaskMovedEvent](../types/TsgcHTMLGanttTaskMovedEvent.md) | `__property TsgcHTMLGanttTaskMovedEvent OnTaskMoved;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure AddTask(const aTitle: string; aStart, aEnd: TDateTime; aProgress: Integer = 0; aColor: TsgcHTMLColor = hcPrimary; const aAssignee: string = '');
function AddTaskEx(const aId, aTitle: string; aStart, aEnd: TDateTime; const aDependsOn: string = ''; aProgress: Integer = 0; aColor: TsgcHTMLColor = hcPrimary; const aAssignee: string = '') : TsgcHTMLGanttTask;
procedure LoadFromDataSet(aDataSet: TDataSet; const aIdField, aTaskField, aStartField, aEndField: string; const aProgressField: string = ''; const aAssigneeField: string = ''; const aDependsOnField: string = '');
procedure ProcessTaskMoved(const aTaskId, aNewStart, aNewEnd: string);
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddTask(const UnicodeString aTitle, System::TDateTime aStart, System::TDateTime aEnd, int aProgress = 0, TsgcHTMLColor aColor = hcPrimary, const UnicodeString aAssignee = '');
TsgcHTMLGanttTask * __fastcall AddTaskEx(const UnicodeString aId, const UnicodeString aTitle, System::TDateTime aStart, System::TDateTime aEnd, const UnicodeString aDependsOn = '', int aProgress = 0, TsgcHTMLColor aColor = hcPrimary, const UnicodeString aAssignee = '');
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aTaskField, const UnicodeString aStartField, const UnicodeString aEndField, const UnicodeString aProgressField = '', const UnicodeString aAssigneeField = '', const UnicodeString aDependsOnField = '');
void __fastcall ProcessTaskMoved(const UnicodeString aTaskId, const UnicodeString aNewStart, const UnicodeString aNewEnd);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```


# TsgcHTMLComponent_Scheduler

unit: sgcHTML_Component_Scheduler
Edition: All-Access

Add `sgcHTML_Component_Scheduler` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SharedLock: TCriticalSection` | `TCriticalSection` | `__property TCriticalSection * SharedLock;` |
| `Events: TsgcHTMLSchedulerEvents` | [TsgcHTMLSchedulerEvents](../types/TsgcHTMLSchedulerEvents.md) | `__property TsgcHTMLSchedulerEvents * Events;` |
| `View: TsgcHTMLSchedulerView` | [TsgcHTMLSchedulerView](../types/TsgcHTMLSchedulerView.md) | `__property TsgcHTMLSchedulerView View;` |
| `CurrentDate: TDateTime` | `TDateTime` | `__property System::TDateTime CurrentDate;` |
| `SchedulerID: string` | `string` | `__property UnicodeString SchedulerID;` |
| `StartHour: Integer` | `Integer` | `__property int StartHour;` |
| `EndHour: Integer` | `Integer` | `__property int EndHour;` |
| `Resources: TsgcHTMLSchedulerResources` | [TsgcHTMLSchedulerResources](../types/TsgcHTMLSchedulerResources.md) | `__property TsgcHTMLSchedulerResources * Resources;` |
| `GroupByResource: Boolean` | `Boolean` | `__property bool GroupByResource;` |
| `TimelineDays: Integer` | `Integer` | `__property int TimelineDays;` |
| `SlotMinutes: Integer` | `Integer` | `__property int SlotMinutes;` |
| `FirstDayOfWeek: TsgcHTMLFirstDayOfWeek` | [TsgcHTMLFirstDayOfWeek](../types/TsgcHTMLFirstDayOfWeek.md) | `__property TsgcHTMLFirstDayOfWeek FirstDayOfWeek;` |
| `ShowToolbar: Boolean` | `Boolean` | `__property bool ShowToolbar;` |
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` |
| `AllowResize: Boolean` | `Boolean` | `__property bool AllowResize;` |
| `LiveSync: Boolean` | `Boolean` | `__property bool LiveSync;` |
| `MaxEventsPerDay: Integer` | `Integer` | `__property int MaxEventsPerDay;` |
| `ActionURL: string` | `string` | `__property UnicodeString ActionURL;` |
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
| `OnSelect: TsgcHTMLSchedulerSelectEvent` | [TsgcHTMLSchedulerSelectEvent](../types/TsgcHTMLSchedulerSelectEvent.md) | `__property TsgcHTMLSchedulerSelectEvent OnSelect;` |
| `OnEventMove: TsgcHTMLSchedulerEventMoveEvent` | [TsgcHTMLSchedulerEventMoveEvent](../types/TsgcHTMLSchedulerEventMoveEvent.md) | `__property TsgcHTMLSchedulerEventMoveEvent OnEventMove;` |
| `OnEventResize: TsgcHTMLSchedulerEventResizeEvent` | [TsgcHTMLSchedulerEventResizeEvent](../types/TsgcHTMLSchedulerEventResizeEvent.md) | `__property TsgcHTMLSchedulerEventResizeEvent OnEventResize;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
procedure Lock;
procedure Unlock;
procedure AddEvent(const aTitle: string; aStart, aEnd: TDateTime; aColor: TsgcHTMLColor = hcPrimary; aAllDay: Boolean = False);
procedure LoadFromDataSet(aDataSet: TDataSet; const aTitleField, aStartField, aEndField: string);
procedure LoadFromDataSet(aDataSet: TDataSet; const aTitleField, aStartField, aEndField, aEventIDField: string; const aResourceIDField: string = ''; const aRecurrenceRuleField: string = '');
function ProcessSelect(aEventIndex: Integer; aDate: TDateTime): string;
procedure GetOccurrences(aRangeStart, aRangeEnd: TDateTime; aList: TList);
class procedure ClearOccurrences(aList: TList);
function GetLiveSyncFragmentHTML: string;
function GetViewFragmentHTML(aDate: TDateTime; aView: TsgcHTMLSchedulerView): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall Lock();
void __fastcall Unlock();
void __fastcall AddEvent(const UnicodeString aTitle, System::TDateTime aStart, System::TDateTime aEnd, TsgcHTMLColor aColor = hcPrimary, bool aAllDay = False);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aTitleField, const UnicodeString aStartField, const UnicodeString aEndField);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aTitleField, const UnicodeString aStartField, const UnicodeString aEndField, const UnicodeString aEventIDField, const UnicodeString aResourceIDField = '', const UnicodeString aRecurrenceRuleField = '');
UnicodeString __fastcall ProcessSelect(int aEventIndex, System::TDateTime aDate);
void __fastcall GetOccurrences(System::TDateTime aRangeStart, System::TDateTime aRangeEnd, TList * aList);
static void __fastcall ClearOccurrences(TList * aList);
UnicodeString __fastcall GetLiveSyncFragmentHTML();
UnicodeString __fastcall GetViewFragmentHTML(System::TDateTime aDate, TsgcHTMLSchedulerView aView);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```


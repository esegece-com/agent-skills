# TsgcHTMLComponent_Calendar

unit: sgcHTML_Component_Calendar
Edition: All-Access

Add `sgcHTML_Component_Calendar` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SharedLock: TCriticalSection` | `TCriticalSection` | `__property TCriticalSection * SharedLock;` |
| `Year: Integer` | `Integer` | `__property int Year;` |
| `Month: Integer` | `Integer` | `__property int Month;` |
| `Events: TsgcHTMLCalendarEvents` | [TsgcHTMLCalendarEvents](../types/TsgcHTMLCalendarEvents.md) | `__property TsgcHTMLCalendarEvents * Events;` |
| `CalendarID: string` | `string` | `__property UnicodeString CalendarID;` |
| `HighlightToday: Boolean` | `Boolean` | `__property bool HighlightToday;` |
| `ShowNavigation: Boolean` | `Boolean` | `__property bool ShowNavigation;` |
| `PrevURL: string` | `string` | `__property UnicodeString PrevURL;` |
| `NextURL: string` | `string` | `__property UnicodeString NextURL;` |
| `TodayClass: string` | `string` | `__property UnicodeString TodayClass;` |
| `NavButtonClass: string` | `string` | `__property UnicodeString NavButtonClass;` |
| `TableClass: string` | `string` | `__property UnicodeString TableClass;` |
| `EventDotSize: Integer` | `Integer` | `__property int EventDotSize;` |
| `ActionURL: string` | `string` | `__property UnicodeString ActionURL;` |
| `FirstDayOfWeek: TsgcHTMLFirstDayOfWeek` | [TsgcHTMLFirstDayOfWeek](../types/TsgcHTMLFirstDayOfWeek.md) | `__property TsgcHTMLFirstDayOfWeek FirstDayOfWeek;` |
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` |
| `LiveSync: Boolean` | `Boolean` | `__property bool LiveSync;` |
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
| `OnSelect: TsgcHTMLCalendarSelectEvent` | [TsgcHTMLCalendarSelectEvent](../types/TsgcHTMLCalendarSelectEvent.md) | `__property TsgcHTMLCalendarSelectEvent OnSelect;` |
| `OnEventMove: TsgcHTMLCalendarEventMoveEvent` | [TsgcHTMLCalendarEventMoveEvent](../types/TsgcHTMLCalendarEventMoveEvent.md) | `__property TsgcHTMLCalendarEventMoveEvent OnEventMove;` |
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
procedure LoadFromDataSet(aDataSet: TDataSet; const aDateField, aTitleField: string);
function ProcessSelect(aDate: TDateTime): string;
function GetMonthHTML(aYear, aMonth: Integer): string;
function GetLiveSyncFragmentHTML: string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall Lock();
void __fastcall Unlock();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aDateField, const UnicodeString aTitleField);
UnicodeString __fastcall ProcessSelect(System::TDateTime aDate);
UnicodeString __fastcall GetMonthHTML(int aYear, int aMonth);
UnicodeString __fastcall GetLiveSyncFragmentHTML();
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```


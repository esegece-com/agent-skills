# TsgcHTMLComponent_DatePicker

unit: sgcHTML_Component_DatePicker
Edition: All-Access

Add `sgcHTML_Component_DatePicker` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Mode: TsgcHTMLDatePickerMode` | [TsgcHTMLDatePickerMode](../types/TsgcHTMLDatePickerMode.md) | `__property TsgcHTMLDatePickerMode Mode;` |
| `ElementName: string` | `string` | `__property UnicodeString ElementName;` |
| `Value: string` | `string` | `__property UnicodeString Value;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `MinDate: string` | `string` | `__property UnicodeString MinDate;` |
| `MaxDate: string` | `string` | `__property UnicodeString MaxDate;` |
| `DatePickerID: string` | `string` | `__property UnicodeString DatePickerID;` |
| `Label_: string` | `string` | `__property UnicodeString Label_;` |
| `Required: Boolean` | `Boolean` | `__property bool Required;` |
| `Size: TsgcHTMLSize` | [TsgcHTMLSize](../types/TsgcHTMLSize.md) | `__property TsgcHTMLSize Size;` |
| `Disabled: Boolean` | `Boolean` | `__property bool Disabled;` |
| `CalendarPopup: Boolean` | `Boolean` | `__property bool CalendarPopup;` |
| `DisplayFormat: string` | `string` | `__property UnicodeString DisplayFormat;` |
| `FirstDayOfWeek: TsgcHTMLFirstDayOfWeek` | [TsgcHTMLFirstDayOfWeek](../types/TsgcHTMLFirstDayOfWeek.md) | `__property TsgcHTMLFirstDayOfWeek FirstDayOfWeek;` |
| `DisabledDates: TStringList` | `TStringList` | `__property TStringList * DisabledDates;` |
| `DisabledWeekDays: TsgcHTMLWeekDays` | `TsgcHTMLWeekDays` | `__property TsgcHTMLWeekDays DisabledWeekDays;` |
| `WeekNumbers: Boolean` | `Boolean` | `__property bool WeekNumbers;` |
| `ShowPresets: Boolean` | `Boolean` | `__property bool ShowPresets;` |
| `Presets: TStringList` | `TStringList` | `__property TStringList * Presets;` |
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
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
function IsDateAllowed(const aISODate: string): Boolean;
function GetDisplayValue: string;
class function ParseDisplayDate(const aText, aFormat: string; out aISODate: string): Boolean;
class function Build(const aName: string; aMode: TsgcHTMLDatePickerMode = dmDate; const aLabel_: string = ''; const aValue: string = ''): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
bool __fastcall IsDateAllowed(const UnicodeString aISODate);
UnicodeString __fastcall GetDisplayValue();
static bool __fastcall ParseDisplayDate(const UnicodeString aText, const UnicodeString aFormat, UnicodeString &aISODate);
static UnicodeString __fastcall Build(const UnicodeString aName, TsgcHTMLDatePickerMode aMode = dmDate, const UnicodeString aLabel_ = '', const UnicodeString aValue = '');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```


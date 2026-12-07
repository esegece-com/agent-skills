# TsgcFMXDateTimePicker

unit: sgcEditors_FMX_Date

Add `sgcEditors_FMX_Date` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DisplayFormat: string` | `string` | `__property UnicodeString DisplayFormat;` |
| `AllowEmpty: Boolean` | `Boolean` | `__property bool AllowEmpty;` |
| `MinDate: TDate` | `TDate` | `__property TDate MinDate;` |
| `MaxDate: TDate` | `TDate` | `__property TDate MaxDate;` |
| `MinTime: TTime` | `TTime` | `__property TTime MinTime;` |
| `MaxTime: TTime` | `TTime` | `__property TTime MaxTime;` |
| `ListInterval: Integer` | `Integer` | `__property int ListInterval;` |
| `DateTime: TDateTime` | `TDateTime` | `__property System::TDateTime DateTime;` |
| `DisabledDates: TStrings` | `TStrings` | `__property TStrings * DisabledDates;` |
| `DisabledWeekDays: TsgcEditorWeekDays` | `TsgcEditorWeekDays` | `__property TsgcEditorWeekDays DisabledWeekDays;` |
| `FirstDayOfWeek: TsgcEditorFirstDayOfWeek` | [TsgcEditorFirstDayOfWeek](../types/TsgcEditorFirstDayOfWeek.md) | `__property TsgcEditorFirstDayOfWeek FirstDayOfWeek;` |
| `ShowWeekNumbers: Boolean` | `Boolean` | `__property bool ShowWeekNumbers;` |
| `TextHint: string` | `string` | `__property UnicodeString TextHint;` |
| `TwoDigitYearPivot: Integer` | `Integer` | `__property int TwoDigitYearPivot;` |
| `AllowDayOnly: Boolean` | `Boolean` | `__property bool AllowDayOnly;` |
| `ClampInvalidDay: Boolean` | `Boolean` | `__property bool ClampInvalidDay;` |
| `DayStepKeys: Boolean` | `Boolean` | `__property bool DayStepKeys;` |
| `ShowTodayButton: Boolean` | `Boolean` | `__property bool ShowTodayButton;` |
| `ShowClearButton: Boolean` | `Boolean` | `__property bool ShowClearButton;` |
| `PickerModel: TsgcDatePickerModel (read-only)` | [TsgcDatePickerModel](../types/TsgcDatePickerModel.md) | `__property TsgcDatePickerModel * PickerModel /* read-only */;` |
| `DropDownCalendar: TsgcCalendarModel (read-only)` | [TsgcCalendarModel](../types/TsgcCalendarModel.md) | `__property TsgcCalendarModel * DropDownCalendar /* read-only */;` |
| `DropDownTimeList: TsgcEditorListModel (read-only)` | [TsgcEditorListModel](../types/TsgcEditorListModel.md) | `__property TsgcEditorListModel * DropDownTimeList /* read-only */;` |
| `IsEmpty: Boolean (read-only)` | `Boolean` | `__property bool IsEmpty /* read-only */;` |
| `DroppedDown: Boolean` | `Boolean` | `__property bool DroppedDown;` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |
| `Model: TsgcEditorModel (read-only)` | [TsgcEditorModel](../types/TsgcEditorModel.md) | `__property TsgcEditorModel * Model /* read-only */;` |
| `InnerEdit: TsgcFMXEditorInnerEdit (read-only)` | [TsgcFMXEditorInnerEdit](../types/TsgcFMXEditorInnerEdit.md) | `__property TsgcFMXEditorInnerEdit * InnerEdit /* read-only */;` |
| `Popup: TsgcFMXEditorPopup (read-only)` | [TsgcFMXEditorPopup](../types/TsgcFMXEditorPopup.md) | `__property TsgcFMXEditorPopup * Popup /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * TextStyle;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Margins` |  | `__property Margins;` |
| `Opacity` |  | `__property Opacity;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDropDown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDropDown;` |
| `OnCloseUp: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnCloseUp;` |
| `OnParseError: TsgcDatePickerParseErrorEvent` | [TsgcDatePickerParseErrorEvent](../types/TsgcDatePickerParseErrorEvent.md) | `__property TsgcDatePickerParseErrorEvent OnParseError;` |
| `OnIsDateDisabled: TsgcCalendarIsDateDisabledEvent` | [TsgcCalendarIsDateDisabledEvent](../types/TsgcCalendarIsDateDisabledEvent.md) | `__property TsgcCalendarIsDateDisabledEvent OnIsDateDisabled;` |
| `OnShortcutKey: TsgcDatePickerShortcutKeyEvent` | [TsgcDatePickerShortcutKeyEvent](../types/TsgcDatePickerShortcutKeyEvent.md) | `__property TsgcDatePickerShortcutKeyEvent OnShortcutKey;` |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnChange;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |

## Methods

Delphi

```pascal
procedure Clear;
function IsDateEnabled(const aDate: TDateTime): Boolean;
function SmartPasteFieldType: TsgcUISmartPasteFieldType;
function SmartPasteGetValue: string;
function SmartPasteSetValue(const aValue: string): Boolean;
procedure SmartPasteAllowedValues(aList: TStrings);
procedure DropDown;
procedure CloseUp(aAccept: Boolean);
function ValidationCheck(out aMessage: string): Boolean;
procedure ValidationSetState(const aMessage: string; aRequired: Boolean);
function ValidationGetValue: string;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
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
void __fastcall Clear();
bool __fastcall IsDateEnabled(const System::TDateTime aDate);
TsgcUISmartPasteFieldType __fastcall SmartPasteFieldType();
UnicodeString __fastcall SmartPasteGetValue();
bool __fastcall SmartPasteSetValue(const UnicodeString aValue);
void __fastcall SmartPasteAllowedValues(TStrings * aList);
void __fastcall DropDown();
void __fastcall CloseUp(bool aAccept);
bool __fastcall ValidationCheck(UnicodeString &aMessage);
void __fastcall ValidationSetState(const UnicodeString aMessage, bool aRequired);
UnicodeString __fastcall ValidationGetValue();
void __fastcall SaveToPNG(TStream * aStream, double aScale = 1);
void __fastcall SaveToPNG(const UnicodeString aFileName, double aScale = 1);
void __fastcall SaveToSVG(TStream * aStream, double aScale = 1);
void __fastcall SaveToSVG(const UnicodeString aFileName, double aScale = 1);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```


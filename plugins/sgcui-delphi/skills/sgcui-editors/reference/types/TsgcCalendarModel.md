# TsgcCalendarModel

kind: class
unit: sgcEditors_Calendar

## Properties

| Delphi | Type |
| --- | --- |
| `FocusedDate: TDateTime` | `TDateTime` |
| `Today: TDateTime` | `TDateTime` |
| `Locale: TsgcEditorLocale` | [TsgcEditorLocale](./TsgcEditorLocale.md) |
| `Width: Double` | `Double` |
| `Height: Double` | `Double` |
| `Date: TDateTime` | `TDateTime` |
| `SelectionMode: TsgcEditorSelectionMode` | [TsgcEditorSelectionMode](./TsgcEditorSelectionMode.md) |
| `RangeStart: TDateTime` | `TDateTime` |
| `RangeEnd: TDateTime` | `TDateTime` |
| `MaxRangeDays: Integer` | `Integer` |
| `MinDate: TDateTime` | `TDateTime` |
| `MaxDate: TDateTime` | `TDateTime` |
| `DisabledDates: TStrings` | `TStrings` |
| `DisabledWeekDays: TsgcEditorWeekDays` | `TsgcEditorWeekDays` |
| `FirstDayOfWeek: TsgcEditorFirstDayOfWeek` | [TsgcEditorFirstDayOfWeek](./TsgcEditorFirstDayOfWeek.md) |
| `ShowWeekNumbers: Boolean` | `Boolean` |
| `WeekNumbering: TsgcEditorWeekNumbering` | [TsgcEditorWeekNumbering](./TsgcEditorWeekNumbering.md) |
| `ShowToday: Boolean` | `Boolean` |
| `ShowOtherMonthDays: Boolean` | `Boolean` |
| `View: TsgcEditorCalendarView` | [TsgcEditorCalendarView](./TsgcEditorCalendarView.md) |
| `DisplayMonth: TDateTime` | `TDateTime` |
| `Painter: TsgcEditorsPainter (read-only)` | [TsgcEditorsPainter](./TsgcEditorsPainter.md) |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnSelect: TNotifyEvent` | `TNotifyEvent` |
| `OnRangeSelect: TNotifyEvent` | `TNotifyEvent` |
| `OnIsDateDisabled: TsgcCalendarIsDateDisabledEvent` | [TsgcCalendarIsDateDisabledEvent](./TsgcCalendarIsDateDisabledEvent.md) |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` |
| `OnDisplayMonthChange: TNotifyEvent` | `TNotifyEvent` |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure GoToDate(const aDate: TDateTime);
function IsDateEnabled(const aDate: TDateTime): Boolean;
function HitTest(aX, aY: Double): Integer;
function CellCount: Integer;
function CellRect(aCell: Integer): TsgcUIRect;
function CellDate(aCell: Integer): TDateTime;
function WeekNumberOfRow(aRow: Integer): Integer;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```


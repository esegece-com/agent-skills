# TsgcCalendarModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `double Date { get; set; }` | `double` |
| `TsgcEditorStrings DisabledDates { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `TsgcEditorWeekDays DisabledWeekDays { get; set; }` | [TsgcEditorWeekDays](TsgcEditorWeekDays.md) |
| `double DisplayMonth { get; set; }` | `double` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `TsgcEditorFirstDayOfWeek FirstDayOfWeek { get; set; }` | [TsgcEditorFirstDayOfWeek](TsgcEditorFirstDayOfWeek.md) |
| `bool Focused { get; set; }` | `bool` |
| `double FocusedDate { get; set; }` | `double` |
| `double Height { get; set; }` | `double` |
| `int HotPart { get; set; }` | `int` |
| `TsgcEditorLocale Locale { get; set; }` | [TsgcEditorLocale](TsgcEditorLocale.md) |
| `double MaxDate { get; set; }` | `double` |
| `int MaxRangeDays { get; set; }` | `int` |
| `double MinDate { get; set; }` | `double` |
| `TsgcUINotifyEvent OnDisplayMonthChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcCalendarIsDateDisabledEvent OnIsDateDisabled { get; set; }` | [TsgcCalendarIsDateDisabledEvent](TsgcCalendarIsDateDisabledEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcUINotifyEvent OnRangeSelect { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnSelect { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnViewChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `double RangeEnd { get; set; }` | `double` |
| `double RangeStart { get; set; }` | `double` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `TsgcEditorSelectionMode SelectionMode { get; set; }` | [TsgcEditorSelectionMode](TsgcEditorSelectionMode.md) |
| `bool ShowOtherMonthDays { get; set; }` | `bool` |
| `bool ShowToday { get; set; }` | `bool` |
| `bool ShowWeekNumbers { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double Today { get; set; }` | `double` |
| `TsgcEditorCalendarView View { get; set; }` | [TsgcEditorCalendarView](TsgcEditorCalendarView.md) |
| `TsgcEditorWeekNumbering WeekNumbering { get; set; }` | [TsgcEditorWeekNumbering](TsgcEditorWeekNumbering.md) |
| `double Width { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `int CellCount()` | `int` |
| `double CellDate(int aCell)` | `double` |
| `TsgcUIRect CellRect(int aCell)` | [TsgcUIRect](TsgcUIRect.md) |
| `void EndUpdate()` | `void` |
| `void GoToDate(double aDate)` | `void` |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsDateEnabled(double aDate)` | `bool` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `int WeekNumberOfRow(int aRow)` | `int` |


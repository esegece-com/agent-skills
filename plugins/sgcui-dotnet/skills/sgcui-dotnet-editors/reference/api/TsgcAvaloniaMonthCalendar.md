# TsgcAvaloniaMonthCalendar

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLMonthCalendar, TsgcFMXMonthCalendar (unit sgcEditors_VCL_Date)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaMonthCalendar x:Name="AvaloniaMonthCalendar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DateProperty` | `double` | `TsgcAvaloniaMonthCalendar` |
| `RangeEndProperty` | `double` | `TsgcAvaloniaMonthCalendar` |
| `RangeStartProperty` | `double` | `TsgcAvaloniaMonthCalendar` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcCalendarModel CalendarModel { get; }` | [TsgcCalendarModel](../types/TsgcCalendarModel.md) |
| `double Date { get; set; }` | `double` |
| `TsgcEditorStrings DisabledDates { get; }` | [TsgcEditorStrings](../types/TsgcEditorStrings.md) |
| `TsgcEditorWeekDays DisabledWeekDays { get; set; }` | [TsgcEditorWeekDays](../types/TsgcEditorWeekDays.md) |
| `double DisplayMonth { get; set; }` | `double` |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFirstDayOfWeek FirstDayOfWeek { get; set; }` | [TsgcEditorFirstDayOfWeek](../types/TsgcEditorFirstDayOfWeek.md) |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `double MaxDate { get; set; }` | `double` |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxRangeDays { get; set; }` | `int` |
| `double MinDate { get; set; }` | `double` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnDisplayMonthChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCalendarIsDateDisabledEvent OnIsDateDisabled { get; set; }` | [TsgcCalendarIsDateDisabledEvent](../types/TsgcCalendarIsDateDisabledEvent.md) |
| `TsgcUINotifyEvent OnRangeSelect { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnSelect { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnViewChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
| `double RangeEnd { get; set; }` | `double` |
| `double RangeStart { get; set; }` | `double` |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcEditorSelectionMode SelectionMode { get; set; }` | [TsgcEditorSelectionMode](../types/TsgcEditorSelectionMode.md) |
| `bool ShowOtherMonthDays { get; set; }` | `bool` |
| `bool ShowToday { get; set; }` | `bool` |
| `bool ShowWeekNumbers { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcEditorCalendarView View { get; set; }` | [TsgcEditorCalendarView](../types/TsgcEditorCalendarView.md) |
| `TsgcEditorWeekNumbering WeekNumbering { get; set; }` | [TsgcEditorWeekNumbering](../types/TsgcEditorWeekNumbering.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `void GoToDate(double aDate)` | `void` |
| `bool HitTest(Point point)` | `bool` |
| `bool IsDateEnabled(double aDate)` | `bool` |
| `int LogicalHeight()` | `int` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `int LogicalWidth()` | `int` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(Stream aStream, double aScale)` | `void` |
| `void SaveToPNG(string aFileName, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, double aScale)` | `void` |
| `void SmartPasteAllowedValues(IList<string> aList)` | `void` |
| `string SmartPasteGetValue()` | `string` |
| `bool SmartPasteSetValue(string aValue)` | `bool` |
| `bool ValidationCheck(out string aMessage)` | `bool` |
| `string ValidationGetValue()` | `string` |
| `void ValidationSetState(string aMessage, bool aRequired)` | `void` |


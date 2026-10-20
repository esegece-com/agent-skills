# TsgcAvaloniaDateTimePicker

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLDateTimePicker, TsgcFMXDateTimePicker (unit sgcEditors_VCL_Date)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDateTimePicker x:Name="AvaloniaDateTimePicker1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `DateProperty` | `double` | `TsgcAvaloniaCustomDatePicker` |
| `DateTimeProperty` | `double` | `TsgcAvaloniaCustomDatePicker` |
| `IsEmptyProperty` | `bool` | `TsgcAvaloniaCustomDatePicker` |
| `TimeProperty` | `double` | `TsgcAvaloniaCustomDatePicker` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowEmpty { get; set; }` | `bool` |
| `double Date { get; set; }` | `double` |
| `double DateTime { get; set; }` | `double` |
| `TsgcEditorStrings DisabledDates { get; }` | [TsgcEditorStrings](../types/TsgcEditorStrings.md) |
| `TsgcEditorWeekDays DisabledWeekDays { get; set; }` | [TsgcEditorWeekDays](../types/TsgcEditorWeekDays.md) |
| `string DisplayFormat { get; set; }` | `string` |
| `TsgcCalendarModel DropDownCalendar { get; }` | [TsgcCalendarModel](../types/TsgcCalendarModel.md) |
| `TsgcEditorListModel DropDownTimeList { get; }` | [TsgcEditorListModel](../types/TsgcEditorListModel.md) |
| `bool DroppedDown { get; set; }` | `bool` |
| `TsgcEditorFirstDayOfWeek FirstDayOfWeek { get; set; }` | [TsgcEditorFirstDayOfWeek](../types/TsgcEditorFirstDayOfWeek.md) |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](../types/TsgcEditorFormatSettings.md) |
| `uint FrameCount { get; }` | `uint` |
| `TsgcAvaloniaEditorInnerEdit InnerEdit { get; }` | `TsgcAvaloniaEditorInnerEdit` |
| `bool IsEmpty { get; }` | `bool` |
| `int ListInterval { get; set; }` | `int` |
| `double MaxDate { get; set; }` | `double` |
| `int MaxFPS { get; set; }` | `int` |
| `double MaxTime { get; set; }` | `double` |
| `double MinDate { get; set; }` | `double` |
| `double MinTime { get; set; }` | `double` |
| `TsgcEditorModel Model { get; }` | [TsgcEditorModel](../types/TsgcEditorModel.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnCloseUp { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnDropDown { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCalendarIsDateDisabledEvent OnIsDateDisabled { get; set; }` | [TsgcCalendarIsDateDisabledEvent](../types/TsgcCalendarIsDateDisabledEvent.md) |
| `TsgcDatePickerParseErrorEvent OnParseError { get; set; }` | [TsgcDatePickerParseErrorEvent](../types/TsgcDatePickerParseErrorEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcDatePickerModel PickerModel { get; }` | [TsgcDatePickerModel](../types/TsgcDatePickerModel.md) |
| `TsgcAvaloniaEditorPopup Popup { get; }` | `TsgcAvaloniaEditorPopup` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowWeekNumbers { get; set; }` | `bool` |
| `TsgcUISmartPasteFieldType SmartPasteFieldType { get; }` | [TsgcUISmartPasteFieldType](../types/TsgcUISmartPasteFieldType.md) |
| `string TextHint { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double Time { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void CloseUp(bool aAccept)` | `void` |
| `void ContentChanged()` | `void` |
| `void DropDown()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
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


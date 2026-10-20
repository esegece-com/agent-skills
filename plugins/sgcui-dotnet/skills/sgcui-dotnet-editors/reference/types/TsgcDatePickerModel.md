# TsgcDatePickerModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveSegment { get; set; }` | `int` |
| `bool AllowEmpty { get; set; }` | `bool` |
| `string DisplayFormat { get; set; }` | `string` |
| `bool DroppedDown { get; set; }` | `bool` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HotPart { get; set; }` | `int` |
| `bool IsEmpty { get; }` | `bool` |
| `TsgcDatePickerKind Kind { get; set; }` | [TsgcDatePickerKind](TsgcDatePickerKind.md) |
| `int ListInterval { get; set; }` | `int` |
| `TsgcEditorLocale Locale { get; set; }` | [TsgcEditorLocale](TsgcEditorLocale.md) |
| `double MaxDate { get; set; }` | `double` |
| `double MaxTime { get; set; }` | `double` |
| `double MinDate { get; set; }` | `double` |
| `double MinTime { get; set; }` | `double` |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcDatePickerParseErrorEvent OnParseError { get; set; }` | [TsgcDatePickerParseErrorEvent](TsgcDatePickerParseErrorEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `int SegmentCount { get; }` | `int` |
| `TsgcEditorDateSegment[] Segments { get; }` | [TsgcEditorDateSegment[]](TsgcEditorDateSegment.md) |
| `bool ShowText { get; set; }` | `bool` |
| `string Text { get; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double Today { get; set; }` | `double` |
| `double Value { get; set; }` | `double` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect ButtonRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `double ClampValue(double aValue)` | `double` |
| `void Clear()` | `void` |
| `bool CommitText(string aText)` | `bool` |
| `string EffectiveFormat()` | `string` |
| `void EndUpdate()` | `void` |
| `void FillTimeList(TsgcEditorStrings aItems)` | `void` |
| `string FormatValue(double aValue)` | `string` |
| `bool HasCalendar()` | `bool` |
| `bool HasDropDown()` | `bool` |
| `bool HasTimeList()` | `bool` |
| `int HitTest(double aX, double aY)` | `int` |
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
| `bool ParseText(string aText, out double aValue)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `int SegmentAt(int aCaret)` | `int` |
| `void SegmentSelection(int aSegment, out int aSelStart, out int aSelLength)` | `void` |
| `bool SelectTimeListItem(int aIndex)` | `bool` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `bool StepSegment(int aSegment, int aDelta)` | `bool` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `int TimeListCount()` | `int` |
| `int TimeListIndexOf(double aTime)` | `int` |
| `double TimeListTime(int aIndex)` | `double` |


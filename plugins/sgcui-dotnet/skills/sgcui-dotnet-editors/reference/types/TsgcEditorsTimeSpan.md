# TsgcEditorsTimeSpan

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowNegative { get; set; }` | `bool` |
| `TsgcTimeSpanDisplayFormat DisplayFormat { get; set; }` | [TsgcTimeSpanDisplayFormat](TsgcTimeSpanDisplayFormat.md) |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcTimeSpanSegments FocusedSegment { get; set; }` | [TsgcTimeSpanSegments](TsgcTimeSpanSegments.md) |
| `int HotPart { get; set; }` | `int` |
| `int Increment { get; set; }` | `int` |
| `TimeSpan MaxValue { get; set; }` | `TimeSpan` |
| `TimeSpan MinValue { get; set; }` | `TimeSpan` |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedPart { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `TsgcTimeSpanSegments Segments { get; set; }` | [TsgcTimeSpanSegments](TsgcTimeSpanSegments.md) |
| `bool ShowButtons { get; set; }` | `bool` |
| `string Text { get; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `TimeSpan Value { get; set; }` | `TimeSpan` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool AutoRepeat(int aPart, int aCount)` | `bool` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect ButtonsRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool CanMoveSegment(bool aForward)` | `bool` |
| `TsgcUIRect DownRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void EndUpdate()` | `void` |
| `string FormatValue(TimeSpan aValue)` | `string` |
| `long GetSegmentValue(TsgcTimeSpanSegments aSegment)` | `long` |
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
| `bool Negate()` | `bool` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcTimeSpanSegments SegmentAt(double aX, double aY)` | [TsgcTimeSpanSegments](TsgcTimeSpanSegments.md) |
| `TsgcUIRect SegmentRect(TsgcTimeSpanSegments aSegment)` | [TsgcUIRect](TsgcUIRect.md) |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `int SmallStep()` | `int` |
| `bool StepBy(TsgcTimeSpanSegments aSegment, int aCount)` | `bool` |
| `bool StepFocused(int aCount)` | `bool` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool TypeDigit(int aDigit)` | `bool` |
| `TsgcUIRect UpRect()` | [TsgcUIRect](TsgcUIRect.md) |


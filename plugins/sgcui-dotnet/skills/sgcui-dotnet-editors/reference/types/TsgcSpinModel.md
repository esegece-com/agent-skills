# TsgcSpinModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowEmpty { get; set; }` | `bool` |
| `TsgcEditorSpinButtons Buttons { get; set; }` | [TsgcEditorSpinButtons](TsgcEditorSpinButtons.md) |
| `int Decimals { get; set; }` | `int` |
| `string DisplayFormat { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](TsgcEditorFormatSettings.md) |
| `int HotPart { get; set; }` | `int` |
| `double Increment { get; set; }` | `double` |
| `bool IsEmpty { get; }` | `bool` |
| `double LargeIncrement { get; set; }` | `double` |
| `double MaxValue { get; set; }` | `double` |
| `double MinValue { get; set; }` | `double` |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcSpinParseErrorEvent OnParseError { get; set; }` | [TsgcSpinParseErrorEvent](TsgcSpinParseErrorEvent.md) |
| `TsgcSpinValidateEvent OnValidate { get; set; }` | [TsgcSpinValidateEvent](TsgcSpinValidateEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedPart { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `string Text { get; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `string Units { get; set; }` | `string` |
| `double Value { get; set; }` | `double` |
| `TsgcEditorSpinValueType ValueType { get; set; }` | [TsgcEditorSpinValueType](TsgcEditorSpinValueType.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |
| `bool Wrap { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `int AccelerationFactor(int aCount)` | `int` |
| `void Assign(object Source)` | `void` |
| `bool AutoRepeat(int aPart, int aCount)` | `bool` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `bool CommitText(string aText)` | `bool` |
| `TsgcUIRect DownRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void EndUpdate()` | `void` |
| `string FormatValue(double aValue)` | `string` |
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
| `double PageStep()` | `double` |
| `bool ParseText(string aText, out double aValue)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `double SmallStep()` | `double` |
| `bool StepBy(double aDelta)` | `bool` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect UnitsRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect UpRect()` | [TsgcUIRect](TsgcUIRect.md) |


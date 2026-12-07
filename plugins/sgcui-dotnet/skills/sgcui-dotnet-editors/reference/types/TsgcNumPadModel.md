# TsgcNumPadModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string Buffer { get; }` | `string` |
| `string CurrentText { get; set; }` | `string` |
| `char DecimalSeparator { get; set; }` | `char` |
| `int Decimals { get; set; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int HotPart { get; set; }` | `int` |
| `int KeySize { get; set; }` | `int` |
| `string MaxValue { get; set; }` | `string` |
| `string MinValue { get; set; }` | `string` |
| `TsgcUINotifyEvent OnEnterKey { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnEscapeKey { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedKey { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `bool ShowLimits { get; set; }` | `bool` |
| `bool ShowSign { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `TsgcUIRect DisplayRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `string DisplayText()` | `string` |
| `void EndUpdate()` | `void` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `int KeyAtPos(double aX, double aY)` | `int` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyEnabled(TsgcEditorNumPadKey aKey)` | `bool` |
| `string KeyName(TsgcEditorNumPadKey aKey)` | `string` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `TsgcUIRect KeyRect(TsgcEditorNumPadKey aKey)` | [TsgcUIRect](TsgcUIRect.md) |
| `string LimitsText()` | `string` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `void PreferredSize(out int aWidth, out int aHeight)` | `void` |
| `bool PressKey(TsgcEditorNumPadKey aKey)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void Reset()` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `bool Validate(out double aValue)` | `bool` |


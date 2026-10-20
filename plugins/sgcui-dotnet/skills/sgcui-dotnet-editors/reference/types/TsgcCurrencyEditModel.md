# TsgcCurrencyEditModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcEditorAllButtons AllButtons { get; }` | [TsgcEditorAllButtons](TsgcEditorAllButtons.md) |
| `bool AllowEmpty { get; set; }` | `bool` |
| `bool AllowNegative { get; set; }` | `bool` |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](TsgcEditorButtons.md) |
| `string CurrencyCode { get; set; }` | `string` |
| `string CurrencySymbol { get; set; }` | `string` |
| `int Decimals { get; set; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcEditorFormatSettings FormatSettings { get; set; }` | [TsgcEditorFormatSettings](TsgcEditorFormatSettings.md) |
| `int HotButton { get; set; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `bool IsEmpty { get; }` | `bool` |
| `decimal MaxValue { get; set; }` | `decimal` |
| `decimal MinValue { get; set; }` | `decimal` |
| `int NegativePattern { get; set; }` | `int` |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](TsgcEditorButtonClickEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](TsgcEditorDrawButtonEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorCurrencyParseErrorEvent OnParseError { get; set; }` | [TsgcEditorCurrencyParseErrorEvent](TsgcEditorCurrencyParseErrorEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PositivePattern { get; set; }` | `int` |
| `int PressedButton { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `TsgcEditorCurrencySymbolMode SymbolMode { get; set; }` | [TsgcEditorCurrencySymbolMode](TsgcEditorCurrencySymbolMode.md) |
| `string Text { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `bool UseGrouping { get; set; }` | `bool` |
| `decimal Value { get; set; }` | `decimal` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `int ButtonAt(double aX, double aY)` | `int` |
| `int ButtonCount()` | `int` |
| `TsgcUIRect ButtonRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void Clear()` | `void` |
| `bool ClickButton(TsgcEditorButton aButton)` | `bool` |
| `bool Commit()` | `bool` |
| `bool CommitText(string aText)` | `bool` |
| `bool DeleteBack(ref int aSelStart, ref int aSelLength)` | `bool` |
| `bool DeleteForward(ref int aSelStart, ref int aSelLength)` | `bool` |
| `string DisplayText()` | `string` |
| `TsgcUIRect EditRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `string EditText()` | `string` |
| `void EndUpdate()` | `void` |
| `bool InsertChar(ref int aSelStart, ref int aSelLength, char aChar)` | `bool` |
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
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `bool SymbolBefore()` | `bool` |
| `TsgcUIRect SymbolRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `string SymbolText()` | `string` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |


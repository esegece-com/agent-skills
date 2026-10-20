# TsgcSearchEditModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcEditorAllButtons AllButtons { get; }` | [TsgcEditorAllButtons](TsgcEditorAllButtons.md) |
| `TsgcEditorButtons Buttons { get; set; }` | [TsgcEditorButtons](TsgcEditorButtons.md) |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcEditorStrings History { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `TsgcEditorListModel HistoryList { get; }` | [TsgcEditorListModel](TsgcEditorListModel.md) |
| `int HistoryMax { get; set; }` | `int` |
| `int HotButton { get; set; }` | `int` |
| `int HotPart { get; set; }` | `int` |
| `TsgcEditorButtonClickEvent OnButtonClick { get; set; }` | [TsgcEditorButtonClickEvent](TsgcEditorButtonClickEvent.md) |
| `TsgcEditorDrawButtonEvent OnDrawButton { get; set; }` | [TsgcEditorDrawButtonEvent](TsgcEditorDrawButtonEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorSearchEvent OnSearch { get; set; }` | [TsgcEditorSearchEvent](TsgcEditorSearchEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `int PressedButton { get; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `int SearchDelay { get; set; }` | `int` |
| `bool ShowClearButton { get; set; }` | `bool` |
| `bool ShowSearchButton { get; set; }` | `bool` |
| `bool ShowText { get; set; }` | `bool` |
| `string Text { get; set; }` | `string` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddToHistory(string aText)` | `void` |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `int ButtonAt(double aX, double aY)` | `int` |
| `int ButtonCount()` | `int` |
| `TsgcUIRect ButtonRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool ClickButton(TsgcEditorButton aButton)` | `bool` |
| `void EndUpdate()` | `void` |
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
| `void Search()` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |


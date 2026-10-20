# TsgcColorPickerModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActivePart { get; set; }` | `int` |
| `byte Alpha { get; set; }` | `byte` |
| `int DragPart { get; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `bool Focused { get; set; }` | `bool` |
| `int FocusedSwatch { get; set; }` | `int` |
| `TsgcEditorHSV HSV { get; }` | [TsgcEditorHSV](TsgcEditorHSV.md) |
| `int HotPart { get; set; }` | `int` |
| `int HotSwatch { get; }` | `int` |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcUINotifyEvent OnSelect { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `TsgcEditorColorParts Parts { get; set; }` | [TsgcEditorColorParts](TsgcEditorColorParts.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `uint SelectedColor { get; set; }` | `uint` |
| `bool ShowText { get; set; }` | `bool` |
| `int SwatchColumns { get; set; }` | `int` |
| `double SwatchSize { get; set; }` | `double` |
| `TsgcEditorStrings Swatches { get; set; }` | [TsgcEditorStrings](TsgcEditorStrings.md) |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIRect AlphaRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `bool CommitHex(string aText)` | `bool` |
| `bool Dragging()` | `bool` |
| `TsgcEditorColorParts EffectiveParts()` | [TsgcEditorColorParts](TsgcEditorColorParts.md) |
| `void EndUpdate()` | `void` |
| `TsgcUIRect HexRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `string HexText()` | `string` |
| `int HitTest(double aX, double aY)` | `int` |
| `TsgcUIRect HueRect()` | [TsgcUIRect](TsgcUIRect.md) |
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
| `TsgcUIRect PreviewRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `TsgcUIRect SVRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `int SelectedSwatch()` | `int` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `int SwatchAt(double aX, double aY)` | `int` |
| `uint SwatchColor(int aIndex)` | `uint` |
| `int SwatchCount()` | `int` |
| `TsgcUIRect SwatchRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect SwatchesRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect TextRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool WantsTab(TsgcEditorShiftState aShift)` | `bool` |


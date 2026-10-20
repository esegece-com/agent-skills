# TsgcRatingModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowClear { get; set; }` | `bool` |
| `int Count { get; set; }` | `int` |
| `uint EmptyColor { get; set; }` | `uint` |
| `bool Enabled { get; set; }` | `bool` |
| `string ErrorText { get; set; }` | `string` |
| `uint FillColor { get; set; }` | `uint` |
| `bool Focused { get; set; }` | `bool` |
| `TsgcEditorRatingGlyph Glyph { get; set; }` | [TsgcEditorRatingGlyph](TsgcEditorRatingGlyph.md) |
| `double GlyphSize { get; set; }` | `double` |
| `int HotPart { get; set; }` | `int` |
| `double HoverValue { get; }` | `double` |
| `TsgcRatingDrawGlyphEvent OnDrawGlyph { get; set; }` | [TsgcRatingDrawGlyphEvent](TsgcRatingDrawGlyphEvent.md) |
| `TsgcRatingHoverEvent OnHover { get; set; }` | [TsgcRatingHoverEvent](TsgcRatingHoverEvent.md) |
| `TsgcEditorMeasureEvent OnMeasure { get; set; }` | [TsgcEditorMeasureEvent](TsgcEditorMeasureEvent.md) |
| `TsgcEditorModelChangeEvent OnModelChange { get; set; }` | [TsgcEditorModelChangeEvent](TsgcEditorModelChangeEvent.md) |
| `TsgcEditorsPainter Painter { get; }` | [TsgcEditorsPainter](TsgcEditorsPainter.md) |
| `TsgcEditorRatingPrecision Precision { get; set; }` | [TsgcEditorRatingPrecision](TsgcEditorRatingPrecision.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool Required { get; set; }` | `bool` |
| `double Spacing { get; set; }` | `double` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double Value { get; set; }` | `double` |
| `double ViewHeight { get; }` | `double` |
| `double ViewWidth { get; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `double DisplayValue()` | `double` |
| `void EndUpdate()` | `void` |
| `double GlyphExtent()` | `double` |
| `TsgcUIRect GlyphRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `int HitTest(double aX, double aY)` | `int` |
| `bool IsInvalid()` | `bool` |
| `bool IsUpdating()` | `bool` |
| `bool KeyDown(ref ushort aKey, TsgcEditorShiftState aShift)` | `bool` |
| `bool KeyPress(ref char aKey)` | `bool` |
| `double MeasureText(string aText, TsgcUIFontStyle aFont)` | `double` |
| `double MinUserValue()` | `double` |
| `bool MouseDown(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseLeave()` | `bool` |
| `bool MouseMove(TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseUp(TsgcEditorMouseButton aButton, TsgcEditorShiftState aShift, double aX, double aY)` | `bool` |
| `bool MouseWheel(TsgcEditorShiftState aShift, int aWheelDelta, double aX, double aY)` | `bool` |
| `void Render(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `double RoundValue(double aValue)` | `double` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SetViewSize(double aWidth, double aHeight)` | `void` |
| `double StepSize()` | `double` |
| `double ValueAt(double aX, double aY)` | `double` |


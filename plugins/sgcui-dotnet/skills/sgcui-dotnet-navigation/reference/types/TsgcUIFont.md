# TsgcUIFont

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `int Ascender { get; }` | `int` |
| `IList<TsgcUIFontAxis> Axes { get; }` | `IList<TsgcUIFontAxis>` |
| `int AxisCount { get; }` | `int` |
| `int BaseLevel { get; set; }` | `int` |
| `int CmapFormat { get; }` | `int` |
| `int Descender { get; }` | `int` |
| `int FallbackCount { get; }` | `int` |
| `int GlyphCount { get; }` | `int` |
| `bool HasKerning { get; }` | `bool` |
| `int InstanceCount { get; }` | `int` |
| `IList<TsgcUIFontInstance> Instances { get; }` | `IList<TsgcUIFontInstance>` |
| `bool IsVariable { get; }` | `bool` |
| `bool Kerning { get; set; }` | `bool` |
| `int LineGap { get; }` | `int` |
| `bool Loaded { get; }` | `bool` |
| `int UnitsPerEm { get; }` | `int` |
| `string Variations { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIFont AddFallbackFile(string aFileName)` | [TsgcUIFont](TsgcUIFont.md) |
| `TsgcUIFont AddFallbackStream(Stream aStream)` | [TsgcUIFont](TsgcUIFont.md) |
| `int AddPlatformFallbacks()` | `int` |
| `int CaretIndex(string aText, double aSize, double aX)` | `int` |
| `double CaretX(string aText, double aSize, int aIndex)` | `double` |
| `int CharToGlyph(uint aCode)` | `int` |
| `void ClearFallbacks()` | `void` |
| `string FitText(string aText, double aSize, double aMaxWidth)` | `string` |
| `void GetDecorationMetrics(out int aUnderlinePosition, out int aUnderlineThickness, out int aStrikeoutPosition, out int aStrikeoutThickness)` | `void` |
| `TsgcUIFont GetFallback(int aIndex)` | [TsgcUIFont](TsgcUIFont.md) |
| `byte[] GetFontData()` | `byte[]` |
| `TsgcUIGlyphOutline GetGlyphOutline(int aGlyph)` | `TsgcUIGlyphOutline` |
| `int GetKerning(int aLeft, int aRight)` | `int` |
| `byte[] GetStaticFontData()` | `byte[]` |
| `int GlyphAdvance(int aGlyph)` | `int` |
| `bool HasGlyph(uint aCode)` | `bool` |
| `bool HasTable(string aTag)` | `bool` |
| `double LineHeight(double aSize)` | `double` |
| `void LoadDefault(bool aBold)` | `void` |
| `void LoadFromFile(string aFileName)` | `void` |
| `void LoadFromFile(string aFileName, string aVariations)` | `void` |
| `void LoadFromStream(Stream aStream)` | `void` |
| `void MeasureText(string aText, double aSize, out double aWidth, out double aAscent, out double aDescent)` | `void` |
| `void MeasureTextSynthetic(string aText, double aSize, double aEmbolden, out double aWidth, out double aAscent, out double aDescent)` | `void` |
| `bool NeedsShaping(string aText)` | `bool` |
| `int ResolveGlyph(uint aCode, out TsgcUIFont aFont)` | `int` |
| `TsgcUIShapedGlyph[] ShapeText(string aText)` | `TsgcUIShapedGlyph[]` |
| `int SpacingGlyphCount(string aText)` | `int` |
| `byte[] TableData(string aTag)` | `byte[]` |
| `double TextWidth(string aText, double aSize)` | `double` |


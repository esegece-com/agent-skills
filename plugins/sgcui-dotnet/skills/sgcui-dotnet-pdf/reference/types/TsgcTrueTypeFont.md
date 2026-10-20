# TsgcTrueTypeFont

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `string FamilyName { get; }` | `string` |
| `string FontName { get; }` | `string` |
| `bool IsBold { get; }` | `bool` |
| `bool IsCFF { get; }` | `bool` |
| `bool IsItalic { get; }` | `bool` |
| `ushort NumGlyphs { get; }` | `ushort` |
| `int ObjectNumber { get; set; }` | `int` |
| `string PostScriptName { get; }` | `string` |
| `ushort UnitsPerEm { get; }` | `ushort` |

## Methods

| Method | Returns |
| --- | --- |
| `byte[] CreateSubset(uint[] AUsedChars)` | `byte[]` |
| `string EncodeGlyphRun(TsgcPDFShapedGlyph[] AGlyphs, double AFontSize, int AUnitsPerEm, string AActualText, string ALang)` | `string` |
| `string EncodeShapedText(string AText, double AFontSize)` | `string` |
| `string EncodeShapedText(string AText, double AFontSize, int ABaseLevel, string ALang, double[] ADx)` | `string` |
| `string EncodeText(string AText)` | `string` |
| `string GenerateToUnicodeCMap(uint[] AUsedChars)` | `string` |
| `int GetAscent()` | `int` |
| `TsgcPDFRect GetBBox()` | [TsgcPDFRect](TsgcPDFRect.md) |
| `int GetCapHeight()` | `int` |
| `ushort GetCharWidth(uint ACharCode)` | `ushort` |
| `int GetDescent()` | `int` |
| `int GetFontDescriptorFlags()` | `int` |
| `ushort GetGlyphIndex(uint ACharCode)` | `ushort` |
| `ushort GetGlyphWidth(ushort AGlyphIndex)` | `ushort` |
| `double GetItalicAngle()` | `double` |
| `int GetStemV()` | `int` |
| `byte[] GetWidths(uint[] AUsedChars)` | `byte[]` |
| `void LoadFromBytes(byte[] AData)` | `void` |
| `void LoadFromFile(string AFileName)` | `void` |
| `void LoadFromStream(Stream AStream)` | `void` |
| `void LoadSystemFont(string AFontName, bool ABold, bool AItalic)` | `void` |
| `double MeasureShapedString(string AText, int ABaseLevel)` | `double` |
| `double MeasureString(string AText)` | `double` |
| `TsgcPDFShapedGlyph[] ShapeText(string AText, int ABaseLevel)` | [TsgcPDFShapedGlyph[]](TsgcPDFShapedGlyph.md) |
| `void WriteToWriter(object AWriter)` | `void` |


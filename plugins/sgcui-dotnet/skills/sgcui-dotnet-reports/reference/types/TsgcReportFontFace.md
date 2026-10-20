# TsgcReportFontFace

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `double Ascent { get; }` | `double` |
| `bool Bold { get; }` | `bool` |
| `double Descent { get; }` | `double` |
| `string FamilyName { get; }` | `string` |
| `string FileName { get; }` | `string` |
| `int FontIndex { get; }` | `int` |
| `bool IsStandard { get; }` | `bool` |
| `bool Italic { get; }` | `bool` |
| `double LineGap { get; }` | `double` |
| `string LoadError { get; }` | `string` |
| `TsgcPDFStandardFont StandardFont { get; }` | [TsgcPDFStandardFont](TsgcPDFStandardFont.md) |

## Methods

| Method | Returns |
| --- | --- |
| `byte[] GetFontData()` | `byte[]` |
| `bool HasGlyph(uint aChar)` | `bool` |
| `int MissingGlyphs(string aText)` | `int` |
| `double[] ShapedAdvances(string aText, double aSize, bool aRightToLeft)` | `double[]` |
| `double TextWidth(string aText, double aSize)` | `double` |


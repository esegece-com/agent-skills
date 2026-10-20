# TsgcReportFontManager

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `bool EmbedStandardFonts { get; set; }` | `bool` |
| `int FaceCount { get; }` | `int` |
| `TsgcStringList FallbackFamilies { get; set; }` | [TsgcStringList](TsgcStringList.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int AddFontFile(string aFileName)` | `int` |
| `int AddFontFolder(string aFolder, bool aRecursive)` | `int` |
| `int AddFontStream(string aFamily, Stream aStream)` | `int` |
| `int AddSystemFonts()` | `int` |
| `TsgcReportFontFace Faces(int aIndex)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `void GetFamilies(TsgcStringList aList)` | `void` |
| `TsgcReportFontFace Resolve(string aFamily, bool aBold, bool aItalic)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace Resolve(TsgcReportFont aFont)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace ResolveEmbeddable(string aFamily, bool aBold, bool aItalic)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace ResolveEmbeddable(TsgcReportFont aFont)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace ResolveForText(string aFamily, bool aBold, bool aItalic, string aText)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace ResolveForText(TsgcReportFont aFont, string aText)` | [TsgcReportFontFace](TsgcReportFontFace.md) |
| `TsgcReportFontFace StandardFace(TsgcPDFStandardFont aFont)` | [TsgcReportFontFace](TsgcReportFontFace.md) |


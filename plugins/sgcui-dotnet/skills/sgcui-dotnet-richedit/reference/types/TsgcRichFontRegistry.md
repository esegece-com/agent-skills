# TsgcRichFontRegistry

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `int FaceCount { get; }` | `int` |
| `bool ScanPlatform { get; set; }` | `bool` |
| `int Version { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddAlias(string aFamily, string aSubstitute)` | `void` |
| `void AddFallbackFile(string aFileName)` | `void` |
| `bool AddFontFile(string aFileName)` | `bool` |
| `bool AddFontStream(Stream aStream, string aFamily)` | `bool` |
| `TsgcUIFont FaceOf(TsgcUIFont aFont, uint aCode)` | [TsgcUIFont](TsgcUIFont.md) |
| `TsgcRichFontFace GetFace(int aIndex)` | [TsgcRichFontFace](TsgcRichFontFace.md) |
| `TsgcRichFontMatch Resolve(string aFamily, bool aBold, bool aItalic)` | [TsgcRichFontMatch](TsgcRichFontMatch.md) |
| `TsgcUIShaper Shaper(TsgcUIFont aFont)` | [TsgcUIShaper](TsgcUIShaper.md) |


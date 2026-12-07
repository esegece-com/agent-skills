# TsgcReportFontManager

kind: class
unit: sgcReports_Fonts

## Properties

| Delphi | Type |
| --- | --- |
| `FaceCount: Integer (read-only)` | `Integer` |
| `Faces[aIndex: Integer]: TsgcReportFontFace (read-only)` | [TsgcReportFontFace](./TsgcReportFontFace.md) |
| `FallbackFamilies: TStrings` | `TStrings` |
| `EmbedStandardFonts: Boolean` | `Boolean` |

## Methods

```pascal
function AddSystemFonts: Integer;
function AddFontFile(const aFileName: string): Integer;
function AddFontFolder(const aFolder: string; aRecursive: Boolean = True): Integer;
function AddFontStream(const aFamily: string; aStream: TStream): Integer;
function Resolve(aFont: TsgcReportFont): TsgcReportFontFace;
function Resolve(const aFamily: string; aBold, aItalic: Boolean): TsgcReportFontFace;
function ResolveForText(aFont: TsgcReportFont; const aText: string): TsgcReportFontFace;
function ResolveForText(const aFamily: string; aBold, aItalic: Boolean; const aText: string): TsgcReportFontFace;
function ResolveEmbeddable(aFont: TsgcReportFont): TsgcReportFontFace;
function ResolveEmbeddable(const aFamily: string; aBold, aItalic: Boolean): TsgcReportFontFace;
function StandardFace(aFont: TsgcPDFStandardFont): TsgcReportFontFace;
procedure GetFamilies(aList: TStrings);
```


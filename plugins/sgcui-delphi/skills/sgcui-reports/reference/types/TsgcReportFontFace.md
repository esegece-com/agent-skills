# TsgcReportFontFace

kind: class
unit: sgcReports_Fonts

## Properties

| Delphi | Type |
| --- | --- |
| `FamilyName: string (read-only)` | `string` |
| `Bold: Boolean (read-only)` | `Boolean` |
| `Italic: Boolean (read-only)` | `Boolean` |
| `IsStandard: Boolean (read-only)` | `Boolean` |
| `StandardFont: TsgcPDFStandardFont (read-only)` | [TsgcPDFStandardFont](./TsgcPDFStandardFont.md) |
| `FileName: string (read-only)` | `string` |
| `FontIndex: Integer (read-only)` | `Integer` |
| `Ascent: Double (read-only)` | `Double` |
| `Descent: Double (read-only)` | `Double` |
| `LineGap: Double (read-only)` | `Double` |
| `LoadError: string (read-only)` | `string` |

## Methods

```pascal
constructor CreateStandard(aFont: TsgcPDFStandardFont);
constructor CreateTrueType(const aFamilyName: string; aBold, aItalic: Boolean; const aFileName: string; aFontIndex: Integer; const aStreamData: TBytes);
function TextWidth(const aText: string; aSize: Double): Double;
function ShapedAdvances(const aText: string; aSize: Double; aRightToLeft: Boolean): TsgcReportAdvances;
function HasGlyph(aChar: Cardinal): Boolean;
function MissingGlyphs(const aText: string): Integer;
function GetFontData: TBytes;
```


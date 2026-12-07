# TsgcTrueTypeFont

kind: class
unit: sgcPDF_Fonts_TrueType

## Properties

| Delphi | Type |
| --- | --- |
| `FontName: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` |
| `PostScriptName: TsgcPDFAnsiString (read-only)` | `TsgcPDFAnsiString` |
| `FamilyName: TsgcPDFWideString (read-only)` | `TsgcPDFWideString` |
| `IsBold: Boolean (read-only)` | `Boolean` |
| `IsItalic: Boolean (read-only)` | `Boolean` |
| `UnitsPerEm: Word (read-only)` | `Word` |
| `NumGlyphs: Word (read-only)` | `Word` |
| `IsCFF: Boolean (read-only)` | `Boolean` |
| `ObjectNumber: Integer` | `Integer` |

## Methods

```pascal
procedure LoadFromFile(const AFileName: string);
procedure LoadFromBytes(const AData: TBytes);
procedure LoadFromStream(AStream: TStream);
procedure LoadSystemFont(const AFontName: TsgcPDFWideString; ABold, AItalic: Boolean);
function GetGlyphIndex(ACharCode: Cardinal): Word;
function GetGlyphWidth(AGlyphIndex: Word): Word;
function GetCharWidth(ACharCode: Cardinal): Word;
function MeasureString(const AText: TsgcPDFWideString): Double;
function MeasureShapedString(const AText: TsgcPDFWideString; ABaseLevel: Integer = -1): Double;
function CreateSubset(const AUsedChars: array of Cardinal): TBytes;
function GetFontDescriptorFlags: Integer;
function GetBBox: TsgcPDFRect;
function GetItalicAngle: Double;
function GetAscent: Integer;
function GetDescent: Integer;
function GetCapHeight: Integer;
function GetXHeight: Integer;
function GetLineGap: Integer;
function GetStemV: Integer;
function GetWidths(const AUsedChars: array of Cardinal): TBytes;
function GenerateToUnicodeCMap(const AUsedChars: array of Cardinal): TsgcPDFAnsiString;
function EncodeText(const AText: TsgcPDFWideString): TsgcPDFAnsiString;
procedure WriteToWriter(AWriter: TObject);
function ShapeText(const AText: TsgcPDFWideString; ABaseLevel: Integer = -1): TsgcPDFShapedGlyphs;
function EncodeShapedText(const AText: TsgcPDFWideString; AFontSize: Double): TsgcPDFAnsiString;
function EncodeShapedText(const AText: TsgcPDFWideString; AFontSize: Double; ABaseLevel: Integer; const ALang: TsgcPDFAnsiString; const ADx: array of Double): TsgcPDFAnsiString;
function EncodeGlyphRun(const AGlyphs: TsgcPDFShapedGlyphs; AFontSize: Double; AUnitsPerEm: Integer; const AActualText: TsgcPDFWideString; const ALang: TsgcPDFAnsiString): TsgcPDFAnsiString;
```


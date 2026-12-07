# TsgcUIFont

kind: class
unit: sgcUICore_Font

## Properties

| Delphi | Type |
| --- | --- |
| `BaseLevel: Integer` | `Integer` |
| `FallbackCount: Integer (read-only)` | `Integer` |
| `Fallbacks[aIndex: Integer]: TsgcUIFont (read-only)` | [TsgcUIFont](./TsgcUIFont.md) |
| `Loaded: Boolean (read-only)` | `Boolean` |
| `Serial: Cardinal (read-only)` | `Cardinal` |
| `UnitsPerEm: Integer (read-only)` | `Integer` |
| `Ascender: Integer (read-only)` | `Integer` |
| `Descender: Integer (read-only)` | `Integer` |
| `LineGap: Integer (read-only)` | `Integer` |
| `GlyphCount: Integer (read-only)` | `Integer` |
| `CmapFormat: Integer (read-only)` | `Integer` |
| `HasKerning: Boolean (read-only)` | `Boolean` |
| `Kerning: Boolean` | `Boolean` |
| `CacheCapacity: Integer` | `Integer` |
| `CacheCount: Integer (read-only)` | `Integer` |
| `Variations: string` | `string` |
| `IsVariable: Boolean (read-only)` | `Boolean` |
| `AxisCount: Integer (read-only)` | `Integer` |
| `Axes[aIndex: Integer]: TsgcUIFontAxis (read-only)` | [TsgcUIFontAxis](./TsgcUIFontAxis.md) |
| `InstanceCount: Integer (read-only)` | `Integer` |
| `Instances[aIndex: Integer]: TsgcUIFontInstance (read-only)` | [TsgcUIFontInstance](./TsgcUIFontInstance.md) |

## Methods

```pascal
procedure LoadFromFile(const aFileName: string);
procedure LoadFromFile(const aFileName, aVariations: string);
procedure LoadFromStream(aStream: TStream);
procedure LoadDefault(aBold: Boolean = False);
procedure LoadPlatformDefault(aBold: Boolean = False);
function CharToGlyph(aCode: Cardinal): Integer;
function GlyphAdvance(aGlyph: Integer): Integer;
function GetKerning(aLeft, aRight: Integer): Integer;
function IsCompositeGlyph(aGlyph: Integer): Boolean;
function GetGlyphOutline(aGlyph: Integer): TsgcUIGlyphOutline;
procedure MeasureText(const aText: string; aSize: Double; out aWidth, aAscent, aDescent: Double);
function TextWidth(const aText: string; aSize: Double): Double;
function LineHeight(aSize: Double): Double;
function FitText(const aText: string; aSize, aMaxWidth: Double): string;
procedure DrawText(aRaster: TsgcUIRasterizer; const aText: string; aX, aY: Double; aSize: Double; aColor: Cardinal; aAngle: Double = 0);
procedure MeasureTextSynthetic(const aText: string; aSize, aEmbolden: Double; out aWidth, aAscent, aDescent: Double);
procedure DrawTextSynthetic(aRaster: TsgcUIRasterizer; const aText: string; aX, aY, aSize: Double; aColor: Cardinal; aAngle, aEmbolden, aSlant: Double);
function SpacingGlyphCount(const aText: string): Integer;
procedure GetDecorationMetrics(out aUnderlinePosition, aUnderlineThickness, aStrikeoutPosition, aStrikeoutThickness: Integer);
class function TextToCodePoints(const aText: string): TsgcUICodePointArray;
function HasTable(const aTag: string): Boolean;
function TableData(const aTag: string): TsgcUIFontBytes;
function GetFontData: TsgcUIFontBytes;
function GetStaticFontData: TsgcUIFontBytes;
function AddFallbackFile(const aFileName: string): TsgcUIFont;
function AddFallbackStream(aStream: TStream): TsgcUIFont;
procedure ClearFallbacks;
function AddPlatformFallbacks: Integer;
class procedure GetPlatformFallbackFiles(aList: TStrings);
function ResolveGlyph(aCode: Cardinal; out aFont: TsgcUIFont): Integer;
function HasGlyph(aCode: Cardinal): Boolean;
function NeedsShaping(const aText: string): Boolean;
function ShapeText(const aText: string): TsgcUIShapedGlyphs;
function CaretX(const aText: string; aSize: Double; aIndex: Integer): Double;
function CaretIndex(const aText: string; aSize, aX: Double): Integer;
```


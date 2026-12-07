# TsgcRatingModel

kind: class
unit: sgcEditors_Rating

## Properties

| Delphi | Type |
| --- | --- |
| `HoverValue: Double (read-only)` | `Double` |
| `ViewWidth: Double (read-only)` | `Double` |
| `ViewHeight: Double (read-only)` | `Double` |
| `Count: Integer` | `Integer` |
| `Precision: TsgcEditorRatingPrecision` | [TsgcEditorRatingPrecision](./TsgcEditorRatingPrecision.md) |
| `Value: Double` | `Double` |
| `Glyph: TsgcEditorRatingGlyph` | [TsgcEditorRatingGlyph](./TsgcEditorRatingGlyph.md) |
| `GlyphSize: Double` | `Double` |
| `Spacing: Double` | `Double` |
| `FillColor: TsgcUIColor` | `TsgcUIColor` |
| `EmptyColor: TsgcUIColor` | `TsgcUIColor` |
| `AllowClear: Boolean` | `Boolean` |
| `Painter: TsgcEditorsPainter (read-only)` | [TsgcEditorsPainter](./TsgcEditorsPainter.md) |
| `Focused: Boolean` | `Boolean` |
| `HotPart: Integer` | `Integer` |
| `ErrorText: string` | `string` |
| `Required: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Enabled: Boolean` | `Boolean` |
| `ReadOnly: Boolean` | `Boolean` |
| `TextStyle: TsgcUITextStyle` | [TsgcUITextStyle](./TsgcUITextStyle.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnHover: TsgcRatingHoverEvent` | [TsgcRatingHoverEvent](./TsgcRatingHoverEvent.md) |
| `OnDrawGlyph: TsgcRatingDrawGlyphEvent` | [TsgcRatingDrawGlyphEvent](./TsgcRatingDrawGlyphEvent.md) |
| `OnModelChange: TsgcEditorModelChangeEvent` | [TsgcEditorModelChangeEvent](./TsgcEditorModelChangeEvent.md) |
| `OnMeasure: TsgcEditorMeasureEvent` | [TsgcEditorMeasureEvent](./TsgcEditorMeasureEvent.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure SetViewSize(aWidth, aHeight: Double);
function RoundValue(aValue: Double): Double;
function StepSize: Double;
function MinUserValue: Double;
function GlyphExtent: Double;
function GlyphRect(aIndex: Integer): TsgcUIRect;
function HitTest(aX, aY: Double): Integer;
function ValueAt(aX, aY: Double): Double;
function DisplayValue: Double;
function KeyDown(var aKey: Word; aShift: TShiftState): Boolean;
function MouseDown(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseMove(aShift: TShiftState; aX, aY: Double): Boolean;
function MouseUp(aButton: TsgcEditorMouseButton; aShift: TShiftState; aX, aY: Double): Boolean;
function MouseLeave: Boolean;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double = 1);
procedure BeginUpdate;
procedure EndUpdate;
function IsUpdating: Boolean;
function IsInvalid: Boolean;
function MeasureText(const aText: string; const aFont: TsgcUIFontStyle): Double;
function KeyPress(var aKey: Char): Boolean;
function MouseWheel(aShift: TShiftState; aWheelDelta: Integer; aX, aY: Double): Boolean;
procedure SaveToPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```


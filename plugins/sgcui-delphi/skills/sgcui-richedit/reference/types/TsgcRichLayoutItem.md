# TsgcRichLayoutItem

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcRichItemKind (read-only)` | [TsgcRichItemKind](./TsgcRichItemKind.md) |
| `Start: Integer (read-only)` | `Integer` |
| `Length: Integer (read-only)` | `Integer` |
| `Text: TsgcRichString (read-only)` | `TsgcRichString` |
| `Level: Integer (read-only)` | `Integer` |
| `Run: Integer (read-only)` | `Integer` |
| `CharFormat: Integer (read-only)` | `Integer` |
| `Link: Integer (read-only)` | `Integer` |
| `Format: TsgcRichCharFormat (read-only)` | [TsgcRichCharFormat](./TsgcRichCharFormat.md) |
| `Face: TsgcUIFont (read-only)` | [TsgcUIFont](./TsgcUIFont.md) |
| `SyntheticBold: Boolean (read-only)` | `Boolean` |
| `SyntheticItalic: Boolean (read-only)` | `Boolean` |
| `Size: Double (read-only)` | `Double` |
| `Scale: Double (read-only)` | `Double` |
| `BaselineShift: Double (read-only)` | `Double` |
| `Glyphs: TsgcUIShapedGlyphs (read-only)` | `TsgcUIShapedGlyphs` |
| `X: Double (read-only)` | `Double` |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `Ascent: Double (read-only)` | `Double` |
| `Descent: Double (read-only)` | `Double` |
| `LineGap: Double (read-only)` | `Double` |
| `InlineObject: TsgcRichInline (read-only)` | [TsgcRichInline](./TsgcRichInline.md) |
| `SpaceCount: Integer (read-only)` | `Integer` |
| `SpaceExtra: Double (read-only)` | `Double` |
| `Trailing: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
function RightToLeft: Boolean;
function CaretX(aOffset: Integer): Double;
function OffsetAtX(aX: Double): Integer;
```


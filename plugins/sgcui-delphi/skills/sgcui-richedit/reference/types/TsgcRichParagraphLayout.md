# TsgcRichParagraphLayout

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Registry: TsgcRichFontRegistry (read-only)` | [TsgcRichFontRegistry](./TsgcRichFontRegistry.md) |
| `Paragraph: TsgcRichParagraph (read-only)` | [TsgcRichParagraph](./TsgcRichParagraph.md) |
| `ParaFormat: TsgcRichParaFormat (read-only)` | [TsgcRichParaFormat](./TsgcRichParaFormat.md) |
| `Width: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `Version: Integer (read-only)` | `Integer` |
| `BaseLevel: Integer (read-only)` | `Integer` |
| `LineCount: Integer (read-only)` | `Integer` |
| `Lines[aIndex: Integer]: TsgcRichLayoutLine (read-only)` | [TsgcRichLayoutLine](./TsgcRichLayoutLine.md) |
| `Marker: TsgcRichLayoutItem (read-only)` | [TsgcRichLayoutItem](./TsgcRichLayoutItem.md) |

## Methods

```pascal
procedure Clear;
procedure Layout(aParagraph: TsgcRichParagraph; aWidth: Double);
function IsCurrent(aWidth: Double): Boolean;
function LineOf(aOffset: Integer; aUpstream: Boolean = False): Integer;
function LineAtY(aY: Double): Integer;
procedure Extents(aParagraph: TsgcRichParagraph; out aMinWidth, aMaxWidth: Double);
```


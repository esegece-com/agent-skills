# TsgcRichLayoutLine

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Start: Integer (read-only)` | `Integer` |
| `Length: Integer (read-only)` | `Integer` |
| `Top: Double (read-only)` | `Double` |
| `Height: Double (read-only)` | `Double` |
| `Baseline: Double (read-only)` | `Double` |
| `Ascent: Double (read-only)` | `Double` |
| `Descent: Double (read-only)` | `Double` |
| `Left: Double (read-only)` | `Double` |
| `Width: Double (read-only)` | `Double` |
| `RightToLeft: Boolean (read-only)` | `Boolean` |
| `EndsWithBreak: Boolean (read-only)` | `Boolean` |
| `ItemCount: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcRichLayoutItem (read-only)` | `TsgcRichLayoutItem` |
| `Stops: TsgcRichCaretStops (read-only)` | `TsgcRichCaretStops` |

## Methods

```pascal
function ItemAt(aOffset: Integer; aUpstream: Boolean = False) : TsgcRichLayoutItem;
function CaretX(aOffset: Integer; aUpstream: Boolean = False): Double;
function OffsetAtX(aX: Double): Integer;
```


# TsgcDiagramPainter

kind: class
unit: sgcDiagram_Render

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcDiagramDocument` | `TsgcDiagramDocument` |
| `ShowGrid: Boolean` | `Boolean` |
| `LevelOfDetail: Boolean` | `Boolean` |
| `ForceDetail: TsgcDiagramDetail` | `TsgcDiagramDetail` |
| `PlainTextSize: Double` | `Double` |
| `Exclude: TList (read-only)` | `TList` |
| `Reach: Double (read-only)` | `Double` |
| `FontVersion: Integer (read-only)` | `Integer` |
| `Statistics: TsgcDiagramPaintStatistics (read-only)` | `TsgcDiagramPaintStatistics` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDrawNode: TsgcDiagramDrawNodeEvent` | `TsgcDiagramDrawNodeEvent` |

## Methods

```pascal
procedure SetFontFile(const aRegular, aBold: string);
procedure PrepareCanvas(aCanvas: TsgcUICanvas);
function DetailFor(const aViewport: TsgcDiagramViewport): TsgcDiagramDetail;
function BackgroundColor: TsgcUIColor;
procedure Paint(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport);
procedure PaintRect(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport; aLeft, aTop, aRight, aBottom: Integer);
procedure PaintItems(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport; aItems: TList);
procedure PaintSelection(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport; aHandles: Boolean = True);
procedure PaintAdorner(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport; aItem: TsgcDiagramItem; aHandles: Boolean = True);
function WrapText(const aText: string; const aWidth, aHeight, aSize: Double; aBold: Boolean): string;
function LabelBounds(aConnector: TsgcDiagramConnector; aIndex: Integer) : TsgcDiagramRect;
procedure ClearCaches;
```


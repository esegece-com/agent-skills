# TsgcDiagramMinimapModel

kind: class
unit: sgcDiagram_Minimap

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `Scale: Double` | `Double` |
| `ViewRect: TsgcDiagramRect` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `NeedsRebuild: Boolean` | `Boolean` |
| `RebuildCount: Integer (read-only)` | `Integer` |
| `Cache: TsgcUIImage (read-only)` | `TsgcUIImage` |
| `CacheValid: Boolean (read-only)` | `Boolean` |
| `MapViewport: TsgcDiagramViewport (read-only)` | [TsgcDiagramViewport](./TsgcDiagramViewport.md) |
| `MapBounds: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `Painter: TsgcDiagramPainter (read-only)` | [TsgcDiagramPainter](./TsgcDiagramPainter.md) |

## Methods

```pascal
procedure SetSize(aWidth, aHeight: Integer);
procedure SetViewport(const aViewport: TsgcDiagramViewport);
procedure DocumentChanged(aChanges: TsgcDiagramChanges);
procedure Rebuild;
function RebuildIfDue(aTick: Cardinal): Boolean;
procedure Paint(aCanvas: TsgcUICanvas);
function WorldFromMinimap(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
function MinimapFromWorld(const aPoint: TsgcDiagramPoint): TsgcDiagramPoint;
function ViewportRect: TsgcDiagramRect;
function MouseDown(const aX, aY: Double; out aCenter: TsgcDiagramPoint): Boolean;
function MouseMove(const aX, aY: Double; out aCenter: TsgcDiagramPoint): Boolean;
procedure MouseUp;
function MouseWheel(aDelta: Integer): Double;
function KeyDown(aKey: Word; out aCenter: TsgcDiagramPoint; out aZoomFactor: Double): Boolean;
function AccessibleText: string;
```


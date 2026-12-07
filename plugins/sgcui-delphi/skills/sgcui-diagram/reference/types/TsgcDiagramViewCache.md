# TsgcDiagramViewCache

kind: class
unit: sgcDiagram_Render

## Properties

| Delphi | Type |
| --- | --- |
| `Painter: TsgcDiagramPainter (read-only)` | `TsgcDiagramPainter` |
| `Raster: TsgcUICanvas_Raster (read-only)` | `TsgcUICanvas_Raster` |
| `CacheViewport: TsgcDiagramViewport (read-only)` | `TsgcDiagramViewport` |
| `Valid: Boolean (read-only)` | `Boolean` |
| `Dirty: Boolean (read-only)` | `Boolean` |
| `Interactive: Boolean` | `Boolean` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DragItems: TList (read-only)` | `TList` |
| `Blits: Integer (read-only)` | `Integer` |
| `Rebuilds: Integer (read-only)` | `Integer` |
| `Repaints: Integer (read-only)` | `Integer` |
| `FrameRestores: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Invalidate;
procedure InvalidateRect(const aRect: TsgcDiagramRect);
procedure DocumentChanged(aChanges: TsgcDiagramChanges; const aDirty: TsgcDiagramRect; aAll: Boolean);
procedure Render(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport);
procedure BeginDrag(aItems: TList);
procedure EndDrag;
procedure PaintDragLayer(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport);
procedure RenderFrame(aCanvas: TsgcUICanvas; const aViewport: TsgcDiagramViewport);
procedure KeepFrameRect(aLeft, aTop, aRight, aBottom: Integer);
procedure ResetFrame;
procedure ResetStatistics;
```


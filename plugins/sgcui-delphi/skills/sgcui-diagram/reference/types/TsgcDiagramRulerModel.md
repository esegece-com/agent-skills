# TsgcDiagramRulerModel

kind: class
unit: sgcDiagram_Ruler

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcDiagramDocument` | [TsgcDiagramDocument](./TsgcDiagramDocument.md) |
| `Units: TsgcDiagramRulerUnits` | [TsgcDiagramRulerUnits](./TsgcDiagramRulerUnits.md) |
| `Thickness: Double` | `Double` |
| `Zoom: Double` | `Double` |
| `OffsetX: Double` | `Double` |
| `OffsetY: Double` | `Double` |
| `Scale: Double` | `Double` |
| `RightToLeft: Boolean` | `Boolean` |
| `Width: Integer (read-only)` | `Integer` |
| `Height: Integer (read-only)` | `Integer` |
| `ThicknessPixels: Integer (read-only)` | `Integer` |
| `ViewLeft: Integer (read-only)` | `Integer` |
| `ViewTop: Integer (read-only)` | `Integer` |
| `ViewWidth: Integer (read-only)` | `Integer` |
| `ViewHeight: Integer (read-only)` | `Integer` |
| `MajorStep: Double (read-only)` | `Double` |
| `MinorStep: Double (read-only)` | `Double` |
| `Divisions: Integer (read-only)` | `Integer` |
| `Decimals: Integer (read-only)` | `Integer` |
| `CursorVisible: Boolean (read-only)` | `Boolean` |
| `Cursor: TsgcDiagramPoint (read-only)` | [TsgcDiagramPoint](./TsgcDiagramPoint.md) |
| `SelectionVisible: Boolean (read-only)` | `Boolean` |
| `Selection: TsgcDiagramRect (read-only)` | [TsgcDiagramRect](./TsgcDiagramRect.md) |
| `GuideDragging: Boolean (read-only)` | `Boolean` |
| `DragGuide: TsgcDiagramDocumentGuide (read-only)` | [TsgcDiagramDocumentGuide](./TsgcDiagramDocumentGuide.md) |
| `DragOverRuler: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure SetViewport(const aViewport: TsgcDiagramViewport);
procedure Layout(aWidth, aHeight: Integer);
function Ticks(aHorizontal: Boolean): TsgcDiagramRulerTickArray;
function WorldToRuler(const aWorld: Double; aHorizontal: Boolean): Double;
function RulerToWorld(const aDevice: Double; aHorizontal: Boolean): Double;
function RulerRect(aHorizontal: Boolean): TsgcDiagramRect;
function CornerRect: TsgcDiagramRect;
function HitTest(const aX, aY: Double): TsgcDiagramRulerHit;
procedure Paint(aCanvas: TsgcUICanvas; aHorizontal: Boolean);
procedure SetCursor(const aWorld: TsgcDiagramPoint);
procedure HideCursor;
procedure SetSelectionExtent(const aRect: TsgcDiagramRect);
procedure ClearSelectionExtent;
function FindGuide(aVertical: Boolean; const aWorldPos, aTolerance: Double): Integer;
procedure BeginGuideDrag(aVertical: Boolean; const aWorldPos: Double);
procedure UpdateGuideDrag(const aX, aY: Double);
function EndGuideDrag(aCommit: Boolean): Boolean;
```


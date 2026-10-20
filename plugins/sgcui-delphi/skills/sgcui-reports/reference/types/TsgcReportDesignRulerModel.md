# TsgcReportDesignRulerModel

kind: class
unit: sgcReportDesign_Ruler

## Properties

| Delphi | Type |
| --- | --- |
| `Units: TsgcReportUnits` | [TsgcReportUnits](./TsgcReportUnits.md) |
| `Thickness: Double` | `Double` |
| `Zoom: Double` | `Double` |
| `Scale: Double` | `Double` |
| `RightToLeft: Boolean` | `Boolean` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `OriginX: Double` | `Double` |
| `OriginY: Double` | `Double` |
| `ContentWidth: Double` | `Double` |
| `MarginLeft: Double` | `Double` |
| `MarginRight: Double` | `Double` |
| `BandHeight: Double` | `Double` |
| `ActiveBandName: string` | `string` |
| `PixelsPerUnit: Double (read-only)` | `Double` |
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
| `SelectionVisible: Boolean (read-only)` | `Boolean` |
| `Guides: TsgcReportDesignGuides (read-only)` | [TsgcReportDesignGuides](./TsgcReportDesignGuides.md) |
| `GuideDragging: Boolean (read-only)` | `Boolean` |
| `DragIndex: Integer (read-only)` | `Integer` |
| `DragOverRuler: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure Layout(aWidth, aHeight: Integer);
function Ticks(aHorizontal: Boolean): TsgcReportDesignRulerTickArray;
function WorldToRuler(const aWorld: Double; aHorizontal: Boolean): Double;
function RulerToWorld(const aDevice: Double; aHorizontal: Boolean): Double;
function RulerRect(aHorizontal: Boolean): TsgcUIRect;
function CornerRect: TsgcUIRect;
function HitTest(const aX, aY: Double): TsgcReportDesignRulerHit;
procedure Paint(aCanvas: TsgcUICanvas; aHorizontal: Boolean);
procedure SetCursor(const aX, aY: Double);
procedure HideCursor;
procedure SetSelectionExtent(const aLeft, aTop, aRight, aBottom: Double);
procedure ClearSelectionExtent;
procedure BeginGuideDrag(aVertical: Boolean; const aWorldPos: Double);
procedure UpdateGuideDrag(const aX, aY: Double);
function EndGuideDrag(aCommit: Boolean): Boolean;
```


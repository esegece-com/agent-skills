# TsgcDiagramRulerModel

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `TsgcDiagramPoint Cursor { get; }` | [TsgcDiagramPoint](TsgcDiagramPoint.md) |
| `bool CursorVisible { get; }` | `bool` |
| `int Decimals { get; }` | `int` |
| `int Divisions { get; }` | `int` |
| `TsgcDiagramDocument Document { get; set; }` | [TsgcDiagramDocument](TsgcDiagramDocument.md) |
| `TsgcDiagramDocumentGuide DragGuide { get; }` | [TsgcDiagramDocumentGuide](TsgcDiagramDocumentGuide.md) |
| `bool DragOverRuler { get; }` | `bool` |
| `bool GuideDragging { get; }` | `bool` |
| `int Height { get; }` | `int` |
| `double MajorStep { get; }` | `double` |
| `double MinorStep { get; }` | `double` |
| `double OffsetX { get; set; }` | `double` |
| `double OffsetY { get; set; }` | `double` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `TsgcDiagramRect Selection { get; }` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `bool SelectionVisible { get; }` | `bool` |
| `double Thickness { get; set; }` | `double` |
| `int ThicknessPixels { get; }` | `int` |
| `TsgcDiagramRulerUnits Units { get; set; }` | [TsgcDiagramRulerUnits](TsgcDiagramRulerUnits.md) |
| `int ViewHeight { get; }` | `int` |
| `int ViewLeft { get; }` | `int` |
| `int ViewTop { get; }` | `int` |
| `int ViewWidth { get; }` | `int` |
| `int Width { get; }` | `int` |
| `double Zoom { get; set; }` | `double` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginGuideDrag(bool aVertical, double aWorldPos)` | `void` |
| `void ClearSelectionExtent()` | `void` |
| `TsgcDiagramRect CornerRect()` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `bool EndGuideDrag(bool aCommit)` | `bool` |
| `int FindGuide(bool aVertical, double aWorldPos, double aTolerance)` | `int` |
| `void HideCursor()` | `void` |
| `TsgcDiagramRulerHit HitTest(double aX, double aY)` | [TsgcDiagramRulerHit](TsgcDiagramRulerHit.md) |
| `void Layout(int aWidth, int aHeight)` | `void` |
| `void Paint(TsgcUICanvas aCanvas, bool aHorizontal)` | `void` |
| `TsgcDiagramRect RulerRect(bool aHorizontal)` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `double RulerToWorld(double aDevice, bool aHorizontal)` | `double` |
| `void SetCursor(TsgcDiagramPoint aWorld)` | `void` |
| `void SetSelectionExtent(TsgcDiagramRect aRect)` | `void` |
| `void SetViewport(TsgcDiagramViewport aViewport)` | `void` |
| `TsgcDiagramRulerTick[] Ticks(bool aHorizontal)` | [TsgcDiagramRulerTick[]](TsgcDiagramRulerTick.md) |
| `void UpdateGuideDrag(double aX, double aY)` | `void` |
| `double WorldToRuler(double aWorld, bool aHorizontal)` | `double` |


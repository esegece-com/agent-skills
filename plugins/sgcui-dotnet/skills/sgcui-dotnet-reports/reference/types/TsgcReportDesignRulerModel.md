# TsgcReportDesignRulerModel

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `string ActiveBandName { get; set; }` | `string` |
| `double BandHeight { get; set; }` | `double` |
| `double ContentWidth { get; set; }` | `double` |
| `bool CursorVisible { get; }` | `bool` |
| `int Decimals { get; }` | `int` |
| `int Divisions { get; }` | `int` |
| `int DragIndex { get; }` | `int` |
| `bool DragOverRuler { get; }` | `bool` |
| `bool GuideDragging { get; }` | `bool` |
| `TsgcReportDesignGuides Guides { get; }` | [TsgcReportDesignGuides](TsgcReportDesignGuides.md) |
| `int Height { get; }` | `int` |
| `double MajorStep { get; }` | `double` |
| `double MarginLeft { get; set; }` | `double` |
| `double MarginRight { get; set; }` | `double` |
| `double MinorStep { get; }` | `double` |
| `double OriginX { get; set; }` | `double` |
| `double OriginY { get; set; }` | `double` |
| `double PixelsPerUnit { get; }` | `double` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double Scale { get; set; }` | `double` |
| `bool SelectionVisible { get; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double Thickness { get; set; }` | `double` |
| `int ThicknessPixels { get; }` | `int` |
| `TsgcReportUnits Units { get; set; }` | [TsgcReportUnits](TsgcReportUnits.md) |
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
| `TsgcUIRect CornerRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `bool EndGuideDrag(bool aCommit)` | `bool` |
| `void HideCursor()` | `void` |
| `TsgcReportDesignRulerHit HitTest(double aX, double aY)` | [TsgcReportDesignRulerHit](TsgcReportDesignRulerHit.md) |
| `void Layout(int aWidth, int aHeight)` | `void` |
| `void Paint(TsgcUICanvas aCanvas, bool aHorizontal)` | `void` |
| `TsgcUIRect RulerRect(bool aHorizontal)` | [TsgcUIRect](TsgcUIRect.md) |
| `double RulerToWorld(double aDevice, bool aHorizontal)` | `double` |
| `void SetCursor(double aX, double aY)` | `void` |
| `void SetSelectionExtent(double aLeft, double aTop, double aRight, double aBottom)` | `void` |
| `TsgcReportDesignRulerTick[] Ticks(bool aHorizontal)` | [TsgcReportDesignRulerTick[]](TsgcReportDesignRulerTick.md) |
| `void UpdateGuideDrag(double aX, double aY)` | `void` |
| `double WorldToRuler(double aWorld, bool aHorizontal)` | `double` |


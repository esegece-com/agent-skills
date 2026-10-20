# TsgcReportDesignRenderer

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `TsgcReportDesignDocument Document { get; set; }` | [TsgcReportDesignDocument](TsgcReportDesignDocument.md) |
| `int PageIndex { get; set; }` | `int` |
| `int PaintedBands { get; }` | `int` |
| `TsgcReport Report { get; set; }` | `TsgcReport` |
| `TsgcReportDesignRenderState State { get; set; }` | [TsgcReportDesignRenderState](TsgcReportDesignRenderState.md) |
| `TsgcReportDesignViewport Viewport { get; set; }` | [TsgcReportDesignViewport](TsgcReportDesignViewport.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyToRuler(TsgcReportDesignRulerModel aRuler, TsgcReportBand aBand)` | `void` |
| `TsgcUIRect BandRect(TsgcReportBand aBand)` | [TsgcUIRect](TsgcUIRect.md) |
| `bool BandToView(TsgcReportBand aBand, double aUX, double aUY, out double aX, out double aY)` | `bool` |
| `TsgcUIRect CaptionRect(TsgcReportBand aBand)` | [TsgcUIRect](TsgcUIRect.md) |
| `void ClearImageCache()` | `void` |
| `TsgcUIRect ContentRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `double DefaultGridSpacing()` | `double` |
| `uint GuideColor()` | `uint` |
| `TsgcReportDesignHit HitTest(double aX, double aY)` | [TsgcReportDesignHit](TsgcReportDesignHit.md) |
| `TsgcUIRect ItemRect(TsgcReportItem aItem)` | [TsgcUIRect](TsgcUIRect.md) |
| `void Layout()` | `void` |
| `TsgcReportPage Page()` | [TsgcReportPage](TsgcReportPage.md) |
| `TsgcUIRect PageRect()` | [TsgcUIRect](TsgcUIRect.md) |
| `void Paint(TsgcUICanvas aCanvas)` | `void` |
| `double PixelsPerUnit()` | `double` |
| `uint SmartLineColor()` | `uint` |
| `double SurfaceHeight()` | `double` |
| `double SurfaceWidth()` | `double` |
| `bool ViewToBand(TsgcReportBand aBand, double aX, double aY, out double aUX, out double aUY)` | `bool` |


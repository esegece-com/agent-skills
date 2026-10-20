# TsgcReportDesignRenderer

kind: class
unit: sgcReportDesign_Render

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcReportDesignDocument` | [TsgcReportDesignDocument](./TsgcReportDesignDocument.md) |
| `Report: TsgcReport` | [TsgcReport](./TsgcReport.md) |
| `PageIndex: Integer` | `Integer` |
| `Viewport: TsgcReportDesignViewport` | [TsgcReportDesignViewport](./TsgcReportDesignViewport.md) |
| `State: TsgcReportDesignRenderState` | [TsgcReportDesignRenderState](./TsgcReportDesignRenderState.md) |
| `PaintedBands: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Layout;
procedure Paint(aCanvas: TsgcUICanvas);
function GuideColor: TsgcUIColor;
function SmartLineColor: TsgcUIColor;
function HitTest(const aX, aY: Double): TsgcReportDesignHit;
function Page: TsgcReportPage;
function PixelsPerUnit: Double;
function DefaultGridSpacing: Double;
function PageRect: TsgcUIRect;
function ContentRect: TsgcUIRect;
function BandRect(aBand: TsgcReportBand): TsgcUIRect;
function CaptionRect(aBand: TsgcReportBand): TsgcUIRect;
function ItemRect(aItem: TsgcReportItem): TsgcUIRect;
function ViewToBand(aBand: TsgcReportBand; const aX, aY: Double; out aUX, aUY: Double): Boolean;
function BandToView(aBand: TsgcReportBand; const aUX, aUY: Double; out aX, aY: Double): Boolean;
function SurfaceWidth: Double;
function SurfaceHeight: Double;
procedure ApplyToRuler(aRuler: TsgcReportDesignRulerModel; aBand: TsgcReportBand);
procedure ClearImageCache;
```


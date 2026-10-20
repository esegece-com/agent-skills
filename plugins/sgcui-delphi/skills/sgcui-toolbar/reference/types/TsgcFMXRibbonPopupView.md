# TsgcFMXRibbonPopupView

kind: class
unit: sgcToolbar_Ribbon_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Controller: TsgcRibbonController (read-only)` | `TsgcRibbonController` |
| `Kind: TsgcRibbonPopupKind (read-only)` | `TsgcRibbonPopupKind` |
| `Group: TsgcRibbonGroup (read-only)` | `TsgcRibbonGroup` |
| `Item: TsgcRibbonItem (read-only)` | `TsgcRibbonItem` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function HitAt(X, Y: Single): TsgcRibbonHit;
procedure ActivateHit(const aHit: TsgcRibbonHit);
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


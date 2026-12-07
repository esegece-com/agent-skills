# TsgcFMXRibbonTitleBarQAT

kind: class
unit: sgcToolbar_RibbonForm_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `RibbonForm: TsgcFMXRibbonForm (read-only)` | [TsgcFMXRibbonForm](./TsgcFMXRibbonForm.md) |
| `Ribbon: TsgcFMXRibbon (read-only)` | [TsgcFMXRibbon](./TsgcFMXRibbon.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
constructor CreateQAT(aRibbonForm: TsgcFMXRibbonForm);
function ShowsQAT: Boolean;
function RibbonRect: TsgcUIRect;
function HitAtPos(X, Y: Single): TsgcRibbonHit;
function FrameHitTest(aX, aY: Integer): Boolean;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


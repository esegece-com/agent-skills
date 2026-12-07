# TsgcFMXTaskDialogView

kind: class
unit: sgcNavigation_Dialog_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Dialog: TsgcFMXTaskDialog (read-only)` | `TsgcFMXTaskDialog` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function HandleKey(aKey: Word; aShift: TShiftState): Boolean;
function DeviceScale: Single;
procedure NotifyAcc(aChange: TsgcTaskDialogAccChange; const aHit: TsgcTaskDialogHit);
procedure Announce(const aText: string; aAssertive: Boolean);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


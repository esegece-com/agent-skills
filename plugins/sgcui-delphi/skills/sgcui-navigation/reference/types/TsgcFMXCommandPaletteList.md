# TsgcFMXCommandPaletteList

kind: class
unit: sgcNavigation_Palette_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Palette: TsgcFMXCommandPalette (read-only)` | `TsgcFMXCommandPalette` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function DeviceScale: Single;
function LayoutScale: Single;
procedure NotifyAcc(aChange: TsgcCommandPaletteAccChange; aIndex: Integer);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


# TsgcFMXCustomGauge

kind: class
unit: sgcGauges_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Gauge: TsgcCustomGauge (read-only)` | [TsgcCustomGauge](./TsgcCustomGauge.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Skin: string` | `string` |
| `SkinData: TsgcGaugeSkin` | [TsgcGaugeSkin](./TsgcGaugeSkin.md) |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnThreshold: TsgcGaugeThresholdEvent` | [TsgcGaugeThresholdEvent](./TsgcGaugeThresholdEvent.md) |

## Methods

```pascal
function GetGauge: TsgcCustomGauge;
procedure SaveToPNG(aStream: TStream; aScale: Double = 1);
procedure SaveToPNG(const aFileName: string; aScale: Double = 1);
procedure SaveToSVG(aStream: TStream; aScale: Double = 1);
procedure SaveToSVG(const aFileName: string; aScale: Double = 1);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


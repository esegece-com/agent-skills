# TsgcFMXDashboardFilterBar

kind: class
unit: sgcDashboard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `FocusIndex: Integer` | `Integer` |
| `Dashboard: TsgcFMXDashboard (read-only)` | [TsgcFMXDashboard](./TsgcFMXDashboard.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function ButtonCount: Integer;
function ChipCount: Integer;
function ButtonText(aIndex: Integer): string;
function ButtonRect(aIndex: Integer): TRectF;
function ChipSource(aIndex: Integer): TsgcDashboardDataSource;
function ChipField(aIndex: Integer): string;
procedure InvokeButton(aIndex: Integer);
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


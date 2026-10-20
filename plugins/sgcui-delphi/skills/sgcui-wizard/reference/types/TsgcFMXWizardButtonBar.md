# TsgcFMXWizardButtonBar

kind: class
unit: sgcWizard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `FocusIndex: Integer (read-only)` | `Integer` |
| `Wizard: TsgcFMXWizard (read-only)` | [TsgcFMXWizard](./TsgcFMXWizard.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function GetButtons: TsgcWizardButtons;
function ButtonCount: Integer;
function Buttons(aIndex: Integer): TsgcWizardButton;
function ButtonRect(aIndex: Integer): TRectF;
function ButtonAt(X, Y: Single): Integer;
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


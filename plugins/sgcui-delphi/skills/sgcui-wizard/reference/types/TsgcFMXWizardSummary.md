# TsgcFMXWizardSummary

kind: class
unit: sgcWizard_FMX

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcWizardSummaryModel (read-only)` | `TsgcWizardSummaryModel` |
| `Wizard: TsgcFMXWizard (read-only)` | `TsgcFMXWizard` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function EditAt(X, Y: Single): Integer;
function EditSection(aIndex: Integer): Boolean;
procedure SummaryChanged;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```


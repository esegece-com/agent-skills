# TsgcVCLReportDesignSurface

kind: class
unit: sgcReports_Designer_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Scale: Double (read-only)` | `Double` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
procedure DragOver(Source: TObject; X, Y: Integer; State: TDragState; var Accept: Boolean);
procedure DragDrop(Source: TObject; X, Y: Integer);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


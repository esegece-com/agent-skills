# TsgcUIVCLFormTitleBar

kind: class
unit: sgcUICore_FormFrame_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Frame: TsgcUIVCLFormFrame (read-only)` | [TsgcUIVCLFormFrame](./TsgcUIVCLFormFrame.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
constructor CreateTitleBar(aFrame: TsgcUIVCLFormFrame);
function PPI: Integer;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


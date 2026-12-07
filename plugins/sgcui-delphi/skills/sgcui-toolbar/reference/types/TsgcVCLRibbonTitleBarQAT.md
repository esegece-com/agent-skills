# TsgcVCLRibbonTitleBarQAT

kind: class
unit: sgcToolbar_RibbonForm_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `RibbonForm: TsgcVCLRibbonForm (read-only)` | [TsgcVCLRibbonForm](./TsgcVCLRibbonForm.md) |
| `Ribbon: TsgcVCLRibbon (read-only)` | [TsgcVCLRibbon](./TsgcVCLRibbon.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
constructor CreateQAT(aRibbonForm: TsgcVCLRibbonForm);
function ShowsQAT: Boolean;
function RibbonRect: TRect;
function HitAtPos(X, Y: Integer): TsgcRibbonHit;
function FrameHitTest(aX, aY: Integer): Boolean;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


# TsgcVCLWizardButtonBar

kind: class
unit: sgcWizard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `FocusIndex: Integer (read-only)` | `Integer` |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](./TsgcVCLWizard.md) |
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
function ButtonRect(aIndex: Integer): TRect;
function ButtonAt(X, Y: Integer): Integer;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


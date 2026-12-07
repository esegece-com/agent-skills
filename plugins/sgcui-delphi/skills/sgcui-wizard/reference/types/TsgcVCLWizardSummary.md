# TsgcVCLWizardSummary

kind: class
unit: sgcWizard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcWizardSummaryModel (read-only)` | `TsgcWizardSummaryModel` |
| `Wizard: TsgcVCLWizard (read-only)` | `TsgcVCLWizard` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `MaxFPS: Integer` | `Integer` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Methods

```pascal
function EditAt(X, Y: Integer): Integer;
function EditSection(aIndex: Integer): Boolean;
procedure SummaryChanged;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


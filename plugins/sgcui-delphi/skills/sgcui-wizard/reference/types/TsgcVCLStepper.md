# TsgcVCLStepper

kind: class
unit: sgcWizard_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](./TsgcStepperModel.md) |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](./TsgcVCLWizard.md) |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](./TsgcWizardSteps.md) |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](./TsgcWizardOrientation.md) |
| `ActiveIndex: Integer` | `Integer` |
| `AutoStates: Boolean` | `Boolean` |
| `ShowDescriptions: Boolean` | `Boolean` |
| `CircleSize: Integer` | `Integer` |
| `ConnectorThickness: Integer` | `Integer` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `Clickable: Boolean` | `Boolean` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `ShowHint: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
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
| `OnStepClick: TsgcWizardStepClickEvent` | [TsgcWizardStepClickEvent](./TsgcWizardStepClickEvent.md) |
| `OnActiveChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function StepAt(X, Y: Integer): Integer;
function StepRect(aIndex: Integer): TRect;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```


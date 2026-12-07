# TsgcVCLStepper

kind: class
unit: sgcWizard_VCL

## Overview

**Unit:** sgcWizard_VCL

**TsgcVCLStepper** is the VCL step indicator, usable on its own. It shows its steps as numbered circles joined by connectors, horizontally or vertically. The hint of a step is its Description. While the control has the focus, Left and Right (Up and Down when vertical) move to the previous or next visible enabled step through the same OnStepClick veto, while Clickable is True. It also publishes Align, Anchors, Constraints, Enabled, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

### Example

```pascal
uses
  SysUtils, Forms, Classes, Controls, StdCtrls, Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_VCL;

procedure TFeaturesForm.StepperExample;
begin
  Stepper := TsgcVCLStepper.Create(Self);
  Stepper.Parent := Self;
  Stepper.Align := alTop;
  Stepper.Height := 80;
  Stepper.Steps.AddStep('Cart', 'Review the items');
  Stepper.Steps.AddStep('Shipping', 'Address and carrier');
  Stepper.Steps.AddStep('Payment', 'Card or transfer');
  Stepper.Steps.AddStep('Done', '', 'OK');
  // AutoStates: the steps before ActiveIndex become completed
  Stepper.ActiveIndex := 1;
  Stepper.OnStepClick := StepperStepClick;
end;

procedure TFeaturesForm.StepperStepClick(Sender: TObject; aIndex: Integer;
  var aAllow: Boolean);
begin
  // aAllow False keeps the current step active
  aAllow := aIndex > 0;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](./TsgcStepperModel.md) | Public, read only. The model of the control. |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](./TsgcVCLWizard.md) | Public, read only. The wizard that hosts the stepper as its band, nil for a standalone stepper. |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](./TsgcWizardSteps.md) | The steps. |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](./TsgcWizardOrientation.md) | woHorizontal (default) or woVertical. |
| `ActiveIndex: Integer` | `Integer` | The active step. Default 0. Setting it by code does not fire OnActiveChange. |
| `AutoStates: Boolean` | `Boolean` | Default True: setting ActiveIndex completes the visible steps before it, unless they are wssError or wssSkipped, and sets the ones after it to wssPending. See Step states. |
| `ShowDescriptions: Boolean` | `Boolean` | Draws the Description of every step below its caption. Default True. |
| `CircleSize: Integer` | `Integer` | The diameter of the step circles, logical pixels. Default 28. |
| `ConnectorThickness: Integer` | `Integer` | The width of the connectors, logical pixels. Default 2. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | A $AARRGGBB accent, 0 (default) uses the accent of the theme. |
| `Clickable: Boolean` | `Boolean` | A click, or the arrow keys, can activate a completed step, or an error step before the active one. Default True. |
| `Align` |  |  |
| `Anchors: TAnchors` | `TAnchors` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |  |
| `Enabled: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |  |
| `MaxFPS: Integer` | `Integer` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |  |
| `ParentBiDiMode: Boolean` | `Boolean` |  |
| `AccessibleName: string` | `string` |  |
| `AccessibleDescription: string` | `string` |  |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnStepClick: TsgcWizardStepClickEvent` | [TsgcWizardStepClickEvent](./TsgcWizardStepClickEvent.md) | A clickable step was clicked, or an arrow key moves to it. aIndex and var aAllow: set aAllow to False to keep the active step. |
| `OnActiveChange: TNotifyEvent` | `TNotifyEvent` | The active step changed by a click or a key. It never fires when ActiveIndex is set by code. |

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

| Methods | Description |
| --- | --- |
| `StepAt` | The step under a client point, -1 when none. |
| `StepRect` | The circle and label of a step in client coordinates, empty when the step is not shown. |

## Method details

### StepAt

The step under a client point, -1 when none.

```pascal
function StepAt(X, Y: Integer): Integer;
```

```cpp
int __fastcall StepAt(int X, int Y);
```

**Returns:** Integer

### StepRect

The circle and label of a step in client coordinates, empty when the step is not shown.

```pascal
function StepRect(aIndex: Integer): TRect;
```

```cpp
TRect __fastcall StepRect(int aIndex);
```

**Returns:** TRect (TRectF on FMX)


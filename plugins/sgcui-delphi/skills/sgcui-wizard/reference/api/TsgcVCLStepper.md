# TsgcVCLStepper

unit: sgcWizard_VCL

Add `sgcWizard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](../types/TsgcStepperModel.md) | `__property TsgcStepperModel * Model /* read-only */;` | Public, read only. The model of the control. |
| `Wizard: TsgcVCLWizard (read-only)` | [TsgcVCLWizard](../types/TsgcVCLWizard.md) | `__property TsgcVCLWizard * Wizard /* read-only */;` | Public, read only. The wizard that hosts the stepper as its band, nil for a standalone stepper. |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](../types/TsgcWizardSteps.md) | `__property TsgcWizardSteps * Steps;` | The steps. |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](../types/TsgcWizardOrientation.md) | `__property TsgcWizardOrientation Orientation;` | woHorizontal (default) or woVertical. |
| `ActiveIndex: Integer` | `Integer` | `__property int ActiveIndex;` | The active step. Default 0. Setting it by code does not fire OnActiveChange. |
| `AutoStates: Boolean` | `Boolean` | `__property bool AutoStates;` | Default True: setting ActiveIndex completes the visible steps before it, unless they are wssError or wssSkipped, and sets the ones after it to wssPending. See Step states. |
| `ShowDescriptions: Boolean` | `Boolean` | `__property bool ShowDescriptions;` | Draws the Description of every step below its caption. Default True. |
| `CircleSize: Integer` | `Integer` | `__property int CircleSize;` | The diameter of the step circles, logical pixels. Default 28. |
| `ConnectorThickness: Integer` | `Integer` | `__property int ConnectorThickness;` | The width of the connectors, logical pixels. Default 2. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | A $AARRGGBB accent, 0 (default) uses the accent of the theme. |
| `Clickable: Boolean` | `Boolean` | `__property bool Clickable;` | A click, or the arrow keys, can activate a completed step, or an error step before the active one. Default True. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStepClick: TsgcWizardStepClickEvent` | [TsgcWizardStepClickEvent](../types/TsgcWizardStepClickEvent.md) | `__property TsgcWizardStepClickEvent OnStepClick;` | A clickable step was clicked, or an arrow key moves to it. aIndex and var aAllow: set aAllow to False to keep the active step. |
| `OnActiveChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnActiveChange;` | The active step changed by a click or a key. It never fires when ActiveIndex is set by code. |

## Methods

Delphi

```pascal
function StepAt(X, Y: Integer): Integer;
function StepRect(aIndex: Integer): TRect;
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
int __fastcall StepAt(int X, int Y);
TRect __fastcall StepRect(int aIndex);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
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


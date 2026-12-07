# TsgcFMXStepper

kind: class
unit: sgcWizard_FMX

## Overview

**Unit:** sgcWizard_FMX

**TsgcFMXStepper** is the FireMonkey step indicator, from Delphi XE6 on, with the same properties, methods and events as TsgcVCLStepper. From 10.1 Berlin on the Hint of the control follows the Description of the step under the mouse. It also publishes Align, Anchors, CanFocus, Enabled, Height, HitTest, Margins, Opacity, Padding, PopupMenu, Position, Size, TabOrder, TabStop, Visible and Width, and OnEnter, OnExit, OnKeyDown, OnKeyUp, OnMouseDown, OnMouseMove, OnMouseUp and OnResize.

### Example

```pascal
uses
  System.SysUtils, System.Classes, FMX.Forms, FMX.Types, FMX.Controls,
  FMX.StdCtrls, FMX.Edit, FMX.Dialogs,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_FMX;

procedure TMainForm.StepperExample;
begin
  Stepper := TsgcFMXStepper.Create(Self);
  Stepper.Parent := Self;
  Stepper.Align := TAlignLayout.Top;
  Stepper.Height := 80;
  Stepper.Steps.AddStep('Cart', 'Review the items');
  Stepper.Steps.AddStep('Shipping', 'Address and carrier');
  Stepper.Steps.AddStep('Payment', 'Card or transfer');
  Stepper.ActiveIndex := 2;
  Stepper.Steps[1].State := wssError;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](./TsgcStepperModel.md) | Public, read only. The model of the control. |
| `Wizard: TsgcFMXWizard (read-only)` | [TsgcFMXWizard](./TsgcFMXWizard.md) | Public, read only. The wizard that hosts the stepper as its band, nil for a standalone stepper. |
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
| `CanFocus` |  |  |
| `Enabled: Boolean` | `Boolean` |  |
| `Height` |  |  |
| `HitTest` |  |  |
| `Margins` |  |  |
| `Opacity` |  |  |
| `Padding` |  |  |
| `PopupMenu` |  |  |
| `Position` |  |  |
| `Size` |  |  |
| `TabOrder: TTabOrder` | `TTabOrder` |  |
| `TabStop: Boolean` | `Boolean` |  |
| `Visible: Boolean` | `Boolean` |  |
| `Width` |  |  |
| `ParentShowHint: Boolean` | `Boolean` |  |
| `ShowHint: Boolean` | `Boolean` |  |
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
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |  |

## Methods

```pascal
function StepAt(X, Y: Single): Integer;
function StepRect(aIndex: Integer): TRectF;
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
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
function StepAt(X, Y: Single): Integer;
```

```cpp
int __fastcall StepAt(float X, float Y);
```

**Returns:** Integer

### StepRect

The circle and label of a step in client coordinates, empty when the step is not shown.

```pascal
function StepRect(aIndex: Integer): TRectF;
```

```cpp
TRectF __fastcall StepRect(int aIndex);
```

**Returns:** TRect (TRectF on FMX)


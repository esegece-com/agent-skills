# TsgcStepperModel

kind: class
unit: sgcWizard_Model

## Overview

**Unit:** sgcWizard_Model

**TsgcStepperModel** is the framework neutral model of a stepper: the steps with their state, the orientation, the active step, the hot step and the layout of the circles, labels and connectors with its hit test. The VCL and FMX steppers own one and publish its properties, and headless rendering paints it with no window. It is meant to be used from the main thread.

### Example

The console program below prints Clickable: Cart, Visible steps: 3, After Shipping: 2, Connectors: 2 and Into Shipping done: TRUE.

```pascal
uses
  SysUtils, Classes,
  sgcUICore_Theme, sgcWizard_Model, sgcWizard_Render;

procedure ModelExample;
var
  oModel: TsgcStepperModel;
  vIndex: Integer;
begin
  oModel := TsgcStepperModel.Create;
  try
    oModel.Steps.AddStep('Cart');
    oModel.Steps.AddStep('Shipping');
    oModel.Steps.AddStep('Payment');
    oModel.ActiveIndex := 1;

    // step rectangles for a stepper of 480 x 80 pixels at scale 1
    oModel.Layout(480, 80);
    vIndex := oModel.HitTest(oModel.Steps[0].CircleRect.Left + 2,
      oModel.Steps[0].CircleRect.Top + 2);
    if (vIndex >= 0) and oModel.IsStepClickable(vIndex) then
      WriteLn('Clickable: ', oModel.Steps[vIndex].Caption);

    WriteLn('Visible steps: ', oModel.VisibleCount);
    WriteLn('After Shipping: ', oModel.NextStep(1));
    WriteLn('Connectors: ', oModel.ConnectorCount);
    WriteLn('Into Shipping done: ', oModel.IsConnectorDone(1));
  finally
    oModel.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `ConnectorCount: Integer (read-only)` | `Integer` | The connectors of the last Layout: FromIndex, ToIndex and the line X1, Y1, X2, Y2 in device pixels. |
| `Connectors[Index: Integer]: TsgcWizardConnector (read-only)` | [TsgcWizardConnector](./TsgcWizardConnector.md) | The connectors of the last Layout: FromIndex, ToIndex and the line X1, Y1, X2, Y2 in device pixels. |
| `HotIndex: Integer` | `Integer` | The step under the mouse, set by the control. A clickable hot step gets a subtle overlay. |
| `LayoutWidth: Integer (read-only)` | `Integer` | The size and scale of the last Layout. |
| `LayoutHeight: Integer (read-only)` | `Integer` | The size and scale of the last Layout. |
| `LayoutScale: Double (read-only)` | `Double` | The size and scale of the last Layout. |
| `Steps: TsgcWizardSteps` | [TsgcWizardSteps](./TsgcWizardSteps.md) | The published properties of the steppers, see TsgcVCLStepper. |
| `Orientation: TsgcWizardOrientation` | [TsgcWizardOrientation](./TsgcWizardOrientation.md) | The published properties of the steppers, see TsgcVCLStepper. |
| `ActiveIndex: Integer` | `Integer` | The published properties of the steppers, see TsgcVCLStepper. |
| `AutoStates: Boolean` | `Boolean` | The published properties of the steppers, see TsgcVCLStepper. |
| `ShowDescriptions: Boolean` | `Boolean` | The published properties of the steppers, see TsgcVCLStepper. |
| `CircleSize: Integer` | `Integer` | The published properties of the steppers, see TsgcVCLStepper. |
| `ConnectorThickness: Integer` | `Integer` | The published properties of the steppers, see TsgcVCLStepper. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | The published properties of the steppers, see TsgcVCLStepper. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | The published properties of the steppers, see TsgcVCLStepper. |
| `Clickable: Boolean` | `Boolean` | The published properties of the steppers, see TsgcVCLStepper. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | Any change of the model. Layout never fires it. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetNamePath: string;
procedure ApplyAutoStates;
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcWizardMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
function HitTest(aX, aY: Double): Integer;
function IsStepClickable(aIndex: Integer): Boolean;
function IsConnectorDone(aToIndex: Integer): Boolean;
function VisibleCount: Integer;
function NextStep(aIndex: Integer): Integer;
function PrevStep(aIndex: Integer): Integer;
function GetAccent: TsgcUIColor;
```

| Methods | Description |
| --- | --- |
| `ApplyAutoStates` | Applies the automatic states now, whatever AutoStates is. |
| `Layout` | Computes the step and connector rectangles for a stepper of aWidth by aHeight device pixels. Every logical size is multiplied by aScale. Without a measure callback or a canvas the label widths are estimated. |
| `HitTest` | The step whose circle or label contains the point of the last Layout, -1 when none. Disabled steps are reported too. |
| `IsStepClickable` | While Clickable, a visible and enabled step that is not the active one is clickable when it is wssCompleted, or wssError before the active step. |
| `IsConnectorDone` | The connector rule, see Step states. |
| `VisibleCount` | The number of visible steps. |
| `NextStep` | The next or previous visible and enabled step, -1 when none. |
| `PrevStep` | The next or previous visible and enabled step, -1 when none. |
| `GetAccent` | The accent in use: AccentColor, or the accent of the theme when it is 0. |

## Method details

### ApplyAutoStates

Applies the automatic states now, whatever AutoStates is.

```pascal
procedure ApplyAutoStates;
```

```cpp
void __fastcall ApplyAutoStates();
```

### Layout

Computes the step and connector rectangles for a stepper of aWidth by aHeight device pixels. Every logical size is multiplied by aScale. Without a measure callback or a canvas the label widths are estimated.

```pascal
procedure Layout(aWidth, aHeight: Integer; aScale: Double = 1);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aMeasure: TsgcWizardMeasureEvent);
procedure Layout(aWidth, aHeight: Integer; aScale: Double; aCanvas: TsgcUICanvas);
```

```cpp
void __fastcall Layout(int aWidth, int aHeight, double aScale = 1);
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcWizardMeasureEvent aMeasure);
void __fastcall Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas * aCanvas);
```

### HitTest

The step whose circle or label contains the point of the last Layout, -1 when none. Disabled steps are reported too.

```pascal
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY);
```

**Returns:** Integer

### IsStepClickable

While Clickable, a visible and enabled step that is not the active one is clickable when it is wssCompleted, or wssError before the active step.

```pascal
function IsStepClickable(aIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsStepClickable(int aIndex);
```

**Returns:** Boolean

### IsConnectorDone

The connector rule, see Step states.

```pascal
function IsConnectorDone(aToIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsConnectorDone(int aToIndex);
```

**Returns:** Boolean

### VisibleCount

The number of visible steps.

```pascal
function VisibleCount: Integer;
```

```cpp
int __fastcall VisibleCount();
```

**Returns:** Integer

### NextStep

The next or previous visible and enabled step, -1 when none.

```pascal
function NextStep(aIndex: Integer): Integer;
```

```cpp
int __fastcall NextStep(int aIndex);
```

**Returns:** Integer

### PrevStep

The next or previous visible and enabled step, -1 when none.

```pascal
function PrevStep(aIndex: Integer): Integer;
```

```cpp
int __fastcall PrevStep(int aIndex);
```

**Returns:** Integer

### GetAccent

The accent in use: AccentColor, or the accent of the theme when it is 0.

```pascal
function GetAccent: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall GetAccent();
```

**Returns:** TsgcUIColor


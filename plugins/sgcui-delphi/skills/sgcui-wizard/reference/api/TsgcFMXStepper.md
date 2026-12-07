# TsgcFMXStepper

unit: sgcWizard_FMX

Add `sgcWizard_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Model: TsgcStepperModel (read-only)` | [TsgcStepperModel](../types/TsgcStepperModel.md) | `__property TsgcStepperModel * Model /* read-only */;` | Public, read only. The model of the control. |
| `Wizard: TsgcFMXWizard (read-only)` | [TsgcFMXWizard](../types/TsgcFMXWizard.md) | `__property TsgcFMXWizard * Wizard /* read-only */;` | Public, read only. The wizard that hosts the stepper as its band, nil for a standalone stepper. |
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
| `CanFocus` |  | `__property CanFocus;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Margins` |  | `__property Margins;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Padding` |  | `__property Padding;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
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
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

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

C++Builder

```cpp
int __fastcall StepAt(float X, float Y);
TRectF __fastcall StepRect(int aIndex);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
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


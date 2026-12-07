# TsgcAvaloniaStepper

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Avalonia
host: Avalonia
delphi: TsgcVCLStepper, TsgcFMXStepper (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcWizard_VCL

**TsgcVCLStepper** is the VCL step indicator, usable on its own. It shows its steps as numbered circles joined by connectors, horizontally or vertically. The hint of a step is its Description. While the control has the focus, Left and Right (Up and Down when vertical) move to the previous or next visible enabled step through the same OnStepClick veto, while Clickable is True. It also publishes Align, Anchors, Constraints, Enabled, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaStepper x:Name="AvaloniaStepper1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaStepper` |
| `ActiveIndexProperty` | `int` | `TsgcAvaloniaStepper` |
| `AutoStatesProperty` | `bool` | `TsgcAvaloniaStepper` |
| `CircleSizeProperty` | `int` | `TsgcAvaloniaStepper` |
| `ClickableProperty` | `bool` | `TsgcAvaloniaStepper` |
| `ConnectorThicknessProperty` | `int` | `TsgcAvaloniaStepper` |
| `OrientationProperty` | `TsgcWizardOrientation` | `TsgcAvaloniaStepper` |
| `ShowDescriptionsProperty` | `bool` | `TsgcAvaloniaStepper` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaStepper` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | A $AARRGGBB accent, 0 (default) uses the accent of the theme. |
| `int ActiveIndex { get; set; }` | `int` | The active step. Default 0. Setting it by code does not fire OnActiveChange. |
| `bool AutoStates { get; set; }` | `bool` | Default True: setting ActiveIndex completes the visible steps before it, unless they are wssError or wssSkipped, and sets the ones after it to wssPending. See Step states. |
| `int CircleSize { get; set; }` | `int` | The diameter of the step circles, logical pixels. Default 28. |
| `bool Clickable { get; set; }` | `bool` | A click, or the arrow keys, can activate a completed step, or an error step before the active one. Default True. |
| `int ConnectorThickness { get; set; }` | `int` | The width of the connectors, logical pixels. Default 2. |
| `bool FocusRingVisible { get; }` | `bool` | |
| `uint FrameCount { get; }` | `uint` | |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcStepperModel Model { get; }` | [TsgcStepperModel](../types/TsgcStepperModel.md) | Public, read only. The model of the control. |
| `TsgcUINotifyEvent OnActiveChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The active step changed by a click or a key. It never fires when ActiveIndex is set by code. |
| `TsgcWizardStepClickEvent OnStepClick { get; set; }` | [TsgcWizardStepClickEvent](../types/TsgcWizardStepClickEvent.md) | A clickable step was clicked, or an arrow key moves to it. aIndex and var aAllow: set aAllow to False to keep the active step. |
| `TsgcWizardOrientation Orientation { get; set; }` | [TsgcWizardOrientation](../types/TsgcWizardOrientation.md) | woHorizontal (default) or woVertical. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `bool ShowDescriptions { get; set; }` | `bool` | Draws the Description of every step below its caption. Default True. |
| `TsgcWizardSteps Steps { get; set; }` | [TsgcWizardSteps](../types/TsgcWizardSteps.md) | The steps. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `TsgcAvaloniaWizard Wizard { get; }` | `TsgcAvaloniaWizard` | Public, read only. The wizard that hosts the stepper as its band, nil for a standalone stepper. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `int StepAt(double X, double Y)` | `int` | The step under a client point, -1 when none. |
| `Rect StepRect(int aIndex)` | `Rect` | The circle and label of a step in client coordinates, empty when the step is not shown. |


# TsgcStepperModel

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Overview

**Unit:** sgcWizard_Model

**TsgcStepperModel** is the framework neutral model of a stepper: the steps with their state, the orientation, the active step, the hot step and the layout of the circles, labels and connectors with its hit test. The VCL and FMX steppers own one and publish its properties, and headless rendering paints it with no window. It is meant to be used from the main thread.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The published properties of the steppers, see TsgcVCLStepper. |
| `int ActiveIndex { get; set; }` | `int` | The published properties of the steppers, see TsgcVCLStepper. |
| `bool AutoStates { get; set; }` | `bool` | The published properties of the steppers, see TsgcVCLStepper. |
| `int CircleSize { get; set; }` | `int` | The published properties of the steppers, see TsgcVCLStepper. |
| `bool Clickable { get; set; }` | `bool` | The published properties of the steppers, see TsgcVCLStepper. |
| `int ConnectorCount { get; }` | `int` | The connectors of the last Layout: FromIndex, ToIndex and the line X1, Y1, X2, Y2 in device pixels. |
| `int ConnectorThickness { get; set; }` | `int` | The published properties of the steppers, see TsgcVCLStepper. |
| `IReadOnlyList<TsgcWizardConnector> Connectors { get; }` | `IReadOnlyList<TsgcWizardConnector>` | The connectors of the last Layout: FromIndex, ToIndex and the line X1, Y1, X2, Y2 in device pixels. |
| `int HotIndex { get; set; }` | `int` | The step under the mouse, set by the control. A clickable hot step gets a subtle overlay. |
| `int LayoutHeight { get; }` | `int` | The size and scale of the last Layout. |
| `double LayoutScale { get; }` | `double` | The size and scale of the last Layout. |
| `int LayoutWidth { get; }` | `int` | The size and scale of the last Layout. |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) | Any change of the model. Layout never fires it. |
| `TsgcWizardOrientation Orientation { get; set; }` | [TsgcWizardOrientation](TsgcWizardOrientation.md) | The published properties of the steppers, see TsgcVCLStepper. |
| `bool ShowDescriptions { get; set; }` | `bool` | The published properties of the steppers, see TsgcVCLStepper. |
| `TsgcWizardSteps Steps { get; set; }` | [TsgcWizardSteps](TsgcWizardSteps.md) | The published properties of the steppers, see TsgcVCLStepper. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) | The published properties of the steppers, see TsgcVCLStepper. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ApplyAutoStates()` | `void` | Applies the automatic states now, whatever AutoStates is. |
| `void Assign(TsgcStepperModel Source)` | `void` | |
| `uint GetAccent()` | `uint` | The accent in use: AccentColor, or the accent of the theme when it is 0. |
| `int HitTest(double aX, double aY)` | `int` | The step whose circle or label contains the point of the last Layout, -1 when none. Disabled steps are reported too. |
| `bool IsConnectorDone(int aToIndex)` | `bool` | The connector rule, see Step states. |
| `bool IsStepClickable(int aIndex)` | `bool` | While Clickable, a visible and enabled step that is not the active one is clickable when it is wssCompleted, or wssError before the active step. |
| `void Layout(int aWidth, int aHeight, double aScale)` | `void` | Computes the step and connector rectangles for a stepper of aWidth by aHeight device pixels. Every logical size is multiplied by aScale. Without a measure callback or a canvas the label widths are estimated. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcWizardMeasureEvent aMeasure)` | `void` | Computes the step and connector rectangles for a stepper of aWidth by aHeight device pixels. Every logical size is multiplied by aScale. Without a measure callback or a canvas the label widths are estimated. |
| `void Layout(int aWidth, int aHeight, double aScale, TsgcUICanvas aCanvas)` | `void` | Computes the step and connector rectangles for a stepper of aWidth by aHeight device pixels. Every logical size is multiplied by aScale. Without a measure callback or a canvas the label widths are estimated. |
| `int NextStep(int aIndex)` | `int` | The next or previous visible and enabled step, -1 when none. |
| `int PrevStep(int aIndex)` | `int` | The next or previous visible and enabled step, -1 when none. |
| `int VisibleCount()` | `int` | The number of visible steps. |


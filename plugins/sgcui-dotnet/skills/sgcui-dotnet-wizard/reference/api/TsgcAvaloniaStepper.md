# TsgcAvaloniaStepper

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Avalonia
host: Avalonia
delphi: TsgcVCLStepper, TsgcFMXStepper (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveIndex { get; set; }` | `int` |
| `bool AutoStates { get; set; }` | `bool` |
| `int CircleSize { get; set; }` | `int` |
| `bool Clickable { get; set; }` | `bool` |
| `int ConnectorThickness { get; set; }` | `int` |
| `bool FocusRingVisible { get; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcStepperModel Model { get; }` | [TsgcStepperModel](../types/TsgcStepperModel.md) |
| `TsgcUINotifyEvent OnActiveChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcWizardStepClickEvent OnStepClick { get; set; }` | [TsgcWizardStepClickEvent](../types/TsgcWizardStepClickEvent.md) |
| `TsgcWizardOrientation Orientation { get; set; }` | [TsgcWizardOrientation](../types/TsgcWizardOrientation.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ShowDescriptions { get; set; }` | `bool` |
| `TsgcWizardSteps Steps { get; set; }` | [TsgcWizardSteps](../types/TsgcWizardSteps.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcAvaloniaWizard Wizard { get; }` | `TsgcAvaloniaWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `int StepAt(double X, double Y)` | `int` |
| `Rect StepRect(int aIndex)` | `Rect` |


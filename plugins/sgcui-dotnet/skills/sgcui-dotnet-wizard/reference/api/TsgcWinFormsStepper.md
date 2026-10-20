# TsgcWinFormsStepper

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.WinForms
host: WinForms
delphi: TsgcVCLStepper, TsgcFMXStepper (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `TsgcWinFormsWizard Wizard { get; }` | `TsgcWinFormsWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `int StepAt(int X, int Y)` | `int` |
| `Rectangle StepRect(int aIndex)` | `Rectangle` |


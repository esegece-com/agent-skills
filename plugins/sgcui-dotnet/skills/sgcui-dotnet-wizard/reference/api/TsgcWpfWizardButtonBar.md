# TsgcWpfWizardButtonBar

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Wpf
host: Wpf

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfWizardButtonBar x:Name="WpfWizardButtonBar1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int FocusIndex { get; }` | `int` |
| `bool FocusRingVisible { get; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcWpfWizard Wizard { get; }` | `TsgcWpfWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `int ButtonAt(double X, double Y)` | `int` |
| `int ButtonCount()` | `int` |
| `Rect ButtonRect(int aIndex)` | `Rect` |
| `TsgcWizardButton Buttons(int aIndex)` | [TsgcWizardButton](../types/TsgcWizardButton.md) |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcWizardButton[] GetButtons()` | [TsgcWizardButton[]](../types/TsgcWizardButton.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


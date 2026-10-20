# TsgcWpfWizard

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Wpf
host: Wpf
delphi: TsgcVCLWizard, TsgcFMXWizard (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfWizard x:Name="WpfWizard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfWizard` |
| `ActivePageIndexProperty` | `int` | `TsgcWpfWizard` |
| `BackCaptionProperty` | `string` | `TsgcWpfWizard` |
| `CancelCaptionProperty` | `string` | `TsgcWpfWizard` |
| `FinishCaptionProperty` | `string` | `TsgcWpfWizard` |
| `NextCaptionProperty` | `string` | `TsgcWpfWizard` |
| `ShowCancelProperty` | `bool` | `TsgcWpfWizard` |
| `StepperPositionProperty` | `TsgcWizardStepperPosition` | `TsgcWpfWizard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfWizard` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcWpfWizardPage ActivePage { get; set; }` | `TsgcWpfWizardPage` |
| `int ActivePageIndex { get; set; }` | `int` |
| `string BackCaption { get; set; }` | `string` |
| `TsgcWpfWizardButtonBar ButtonBar { get; }` | `TsgcWpfWizardButtonBar` |
| `string CancelCaption { get; set; }` | `string` |
| `string FinishCaption { get; set; }` | `string` |
| `string NextCaption { get; set; }` | `string` |
| `TsgcWizardPageChangeEvent OnBeforePageChange { get; set; }` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFinish { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnPageChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `int PageCount { get; }` | `int` |
| `TsgcWpfWizardPages Pages { get; }` | [TsgcWpfWizardPages](../types/TsgcWpfWizardPages.md) |
| `bool ShowCancel { get; set; }` | `bool` |
| `TsgcWpfStepper Stepper { get; }` | `TsgcWpfStepper` |
| `TsgcWizardStepperPosition StepperPosition { get; set; }` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWpfWizardPage AddPage(string aCaption)` | `TsgcWpfWizardPage` |
| `bool Back()` | `bool` |
| `void BeginInit()` | `void` |
| `void Cancel()` | `void` |
| `void EndInit()` | `void` |
| `bool Finish()` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GoToPage(int aIndex)` | `bool` |
| `int IndexOfPage(TsgcWpfWizardPage aPage)` | `int` |
| `bool IsLastPage()` | `bool` |
| `bool Next()` | `bool` |
| `int NextPageIndex(int aIndex)` | `int` |
| `int PrevPageIndex(int aIndex)` | `int` |


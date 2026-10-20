# TsgcAvaloniaWizard

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Avalonia
host: Avalonia
delphi: TsgcVCLWizard, TsgcFMXWizard (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaWizard x:Name="AvaloniaWizard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaWizard` |
| `ActivePageIndexProperty` | `int` | `TsgcAvaloniaWizard` |
| `BackCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `CancelCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `FinishCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `NextCaptionProperty` | `string` | `TsgcAvaloniaWizard` |
| `ShowCancelProperty` | `bool` | `TsgcAvaloniaWizard` |
| `StepperPositionProperty` | `TsgcWizardStepperPosition` | `TsgcAvaloniaWizard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaWizard` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcAvaloniaWizardPage ActivePage { get; set; }` | `TsgcAvaloniaWizardPage` |
| `int ActivePageIndex { get; set; }` | `int` |
| `string BackCaption { get; set; }` | `string` |
| `TsgcAvaloniaWizardButtonBar ButtonBar { get; }` | `TsgcAvaloniaWizardButtonBar` |
| `string CancelCaption { get; set; }` | `string` |
| `string FinishCaption { get; set; }` | `string` |
| `string NextCaption { get; set; }` | `string` |
| `TsgcWizardPageChangeEvent OnBeforePageChange { get; set; }` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFinish { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnPageChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `int PageCount { get; }` | `int` |
| `AvaloniaList<TsgcAvaloniaWizardPage> Pages { get; }` | `AvaloniaList<TsgcAvaloniaWizardPage>` |
| `bool ShowCancel { get; set; }` | `bool` |
| `TsgcAvaloniaStepper Stepper { get; }` | `TsgcAvaloniaStepper` |
| `TsgcWizardStepperPosition StepperPosition { get; set; }` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcAvaloniaWizardPage AddPage(string aCaption)` | `TsgcAvaloniaWizardPage` |
| `bool Back()` | `bool` |
| `void Cancel()` | `void` |
| `bool Finish()` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GoToPage(int aIndex)` | `bool` |
| `int IndexOfPage(TsgcAvaloniaWizardPage aPage)` | `int` |
| `bool IsLastPage()` | `bool` |
| `bool Next()` | `bool` |
| `int NextPageIndex(int aIndex)` | `int` |
| `int PrevPageIndex(int aIndex)` | `int` |
| `void Render(DrawingContext context)` | `void` |


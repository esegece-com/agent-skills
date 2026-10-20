# TsgcWinFormsWizard

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.WinForms
host: WinForms
delphi: TsgcVCLWizard, TsgcFMXWizard (unit sgcWizard_VCL)

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `TsgcWinFormsWizardPage ActivePage { get; set; }` | `TsgcWinFormsWizardPage` |
| `int ActivePageIndex { get; set; }` | `int` |
| `string BackCaption { get; set; }` | `string` |
| `TsgcWinFormsWizardButtonBar ButtonBar { get; }` | `TsgcWinFormsWizardButtonBar` |
| `string CancelCaption { get; set; }` | `string` |
| `string FinishCaption { get; set; }` | `string` |
| `string NextCaption { get; set; }` | `string` |
| `TsgcWizardPageChangeEvent OnBeforePageChange { get; set; }` | [TsgcWizardPageChangeEvent](../types/TsgcWizardPageChangeEvent.md) |
| `TsgcUINotifyEvent OnCancel { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnFinish { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnPageChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `int PageCount { get; }` | `int` |
| `ReadOnlyCollection<TsgcWinFormsWizardPage> Pages { get; }` | `ReadOnlyCollection<TsgcWinFormsWizardPage>` |
| `bool ShowCancel { get; set; }` | `bool` |
| `TsgcWinFormsStepper Stepper { get; }` | `TsgcWinFormsStepper` |
| `TsgcWizardStepperPosition StepperPosition { get; set; }` | [TsgcWizardStepperPosition](../types/TsgcWizardStepperPosition.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWinFormsWizardPage AddPage(string aCaption)` | `TsgcWinFormsWizardPage` |
| `bool Back()` | `bool` |
| `void Cancel()` | `void` |
| `bool Finish()` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GoToPage(int aIndex)` | `bool` |
| `int IndexOfPage(TsgcWinFormsWizardPage aPage)` | `int` |
| `bool IsLastPage()` | `bool` |
| `bool Next()` | `bool` |
| `int NextPageIndex(int aIndex)` | `int` |
| `int PrevPageIndex(int aIndex)` | `int` |


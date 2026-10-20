# TsgcWizardSteps

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcWizardStep this[int Index] { get; set; }` | [TsgcWizardStep](TsgcWizardStep.md) |
| `TsgcStepperModel Owner { get; }` | [TsgcStepperModel](TsgcStepperModel.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWizardStep Add()` | [TsgcWizardStep](TsgcWizardStep.md) |
| `TsgcWizardStep AddStep(string aCaption, string aDescription, string aGlyph)` | [TsgcWizardStep](TsgcWizardStep.md) |
| `void Assign(TsgcWizardSteps Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcWizardStep aItem)` | `int` |


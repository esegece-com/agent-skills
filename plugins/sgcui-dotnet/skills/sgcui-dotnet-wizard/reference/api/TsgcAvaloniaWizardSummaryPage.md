# TsgcAvaloniaWizardSummaryPage

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Avalonia
host: Avalonia

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaWizardSummaryPage x:Name="AvaloniaWizardSummaryPage1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `CaptionProperty` | `string` | `TsgcAvaloniaWizardPage` |
| `DescriptionProperty` | `string` | `TsgcAvaloniaWizardPage` |
| `SkipProperty` | `bool` | `TsgcAvaloniaWizardPage` |
| `StepGlyphProperty` | `string` | `TsgcAvaloniaWizardPage` |

## Properties

| Property | Type |
| --- | --- |
| `string Caption { get; set; }` | `string` |
| `string Description { get; set; }` | `string` |
| `int PageIndex { get; }` | `int` |
| `bool Skip { get; set; }` | `bool` |
| `string StepGlyph { get; set; }` | `string` |
| `TsgcAvaloniaWizardSummary Summary { get; }` | `TsgcAvaloniaWizardSummary` |
| `TsgcAvaloniaWizard Wizard { get; }` | `TsgcAvaloniaWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |


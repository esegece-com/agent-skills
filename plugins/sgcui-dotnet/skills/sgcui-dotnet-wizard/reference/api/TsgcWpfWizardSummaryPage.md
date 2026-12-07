# TsgcWpfWizardSummaryPage

namespace: esegece.sgcWizard
assembly: esegece.sgcWizard.Wpf
host: Wpf

Add `using esegece.sgcWizard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfWizardSummaryPage x:Name="WpfWizardSummaryPage1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `CaptionProperty` | `string` | `TsgcWpfWizardPage` |
| `DescriptionProperty` | `string` | `TsgcWpfWizardPage` |
| `SkipProperty` | `bool` | `TsgcWpfWizardPage` |
| `StepGlyphProperty` | `string` | `TsgcWpfWizardPage` |

## Properties

| Property | Type |
| --- | --- |
| `string Caption { get; set; }` | `string` |
| `UIElement Content { get; set; }` | `UIElement` |
| `string Description { get; set; }` | `string` |
| `int PageIndex { get; }` | `int` |
| `bool Skip { get; set; }` | `bool` |
| `string StepGlyph { get; set; }` | `string` |
| `TsgcWpfWizardSummary Summary { get; }` | `TsgcWpfWizardSummary` |
| `TsgcWpfWizard Wizard { get; }` | `TsgcWpfWizard` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |


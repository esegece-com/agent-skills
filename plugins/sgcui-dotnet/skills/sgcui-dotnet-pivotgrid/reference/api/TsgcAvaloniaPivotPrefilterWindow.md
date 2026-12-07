# TsgcAvaloniaPivotPrefilterWindow

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotPrefilterWindow x:Name="AvaloniaPivotPrefilterWindow1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAvaloniaPivotPrefilterBuilder Builder { get; }` | `TsgcAvaloniaPivotPrefilterBuilder` |
| `Button CancelButton { get; }` | `Button` |
| `Button ClearButton { get; }` | `Button` |
| `TextBlock ErrorLabel { get; }` | `TextBlock` |
| `string ErrorText { get; }` | `string` |
| `Button OKButton { get; }` | `Button` |
| `bool Result { get; }` | `bool` |
| `TextBlock Summary { get; }` | `TextBlock` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickCancel()` | `void` |
| `void ClickClear()` | `void` |
| `void ClickOK()` | `void` |
| `Task<bool> Execute(TsgcPivotEngine aEngine, TsgcUITheme aTheme, bool aRightToLeft, string aCaption, Window aOwner)` | `Task<bool>` |


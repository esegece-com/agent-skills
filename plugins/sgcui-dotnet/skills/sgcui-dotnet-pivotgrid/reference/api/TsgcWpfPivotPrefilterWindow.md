# TsgcWpfPivotPrefilterWindow

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Wpf
host: Wpf

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPivotPrefilterWindow x:Name="WpfPivotPrefilterWindow1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWpfPivotPrefilterBuilder Builder { get; }` | `TsgcWpfPivotPrefilterBuilder` |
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
| `void ClickClear()` | `void` |
| `void ClickOK()` | `void` |
| `bool Execute(TsgcPivotEngine aEngine, TsgcUITheme aTheme, bool aRightToLeft, string aCaption, Window aOwner)` | `bool` |


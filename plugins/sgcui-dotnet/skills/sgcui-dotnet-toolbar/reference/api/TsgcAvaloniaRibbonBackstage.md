# TsgcAvaloniaRibbonBackstage

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar.Avalonia
host: Avalonia
delphi: TsgcVCLRibbonBackstage, TsgcFMXRibbonBackstage (unit sgcToolbar_Ribbon_VCL)

Add `using esegece.sgcToolbar;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaRibbonBackstage x:Name="AvaloniaRibbonBackstage1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `int FocusedCommand { get; set; }` | `int` |
| `TsgcAvaloniaRibbonBackstageNav Nav { get; }` | `TsgcAvaloniaRibbonBackstageNav` |
| `TsgcAvaloniaRibbonBackstagePage Page { get; }` | `TsgcAvaloniaRibbonBackstagePage` |
| `Border PageHost { get; }` | `Border` |
| `int PageIndex { get; set; }` | `int` |
| `IList<TsgcAvaloniaRibbonBackstagePage> Pages { get; }` | `IList<TsgcAvaloniaRibbonBackstagePage>` |
| `int SelectedCommand { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClickCommand(int aIndex)` | `void` |
| `int CommandAtPos(double X, double Y)` | `int` |
| `double NavWidth()` | `double` |
| `void SelectPage(int aIndex)` | `void` |


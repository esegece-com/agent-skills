# TsgcAvaloniaGridOperatorMenu

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Avalonia
host: Avalonia

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaGridOperatorMenu x:Name="AvaloniaGridOperatorMenu1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcGridOperatorEvent OnSelect { get; set; }` | [TsgcGridOperatorEvent](../types/TsgcGridOperatorEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Build(int aCol, TsgcGridDataType aDataType, TsgcGridFilterOperator aCurrent)` | `void` |


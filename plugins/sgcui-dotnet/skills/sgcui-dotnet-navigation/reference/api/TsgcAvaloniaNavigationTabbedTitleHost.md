# TsgcAvaloniaNavigationTabbedTitleHost

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation.Avalonia
host: Avalonia

Add `using esegece.sgcNavigation;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaNavigationTabbedTitleHost x:Name="AvaloniaNavigationTabbedTitleHost1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAvaloniaNavigationTabbedWindow Owner { get; }` | [TsgcAvaloniaNavigationTabbedWindow](../types/TsgcAvaloniaNavigationTabbedWindow.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool FrameHitTest(int aX, int aY)` | `bool` |


# TsgcAvaloniaValidationSummary

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Avalonia
host: Avalonia
delphi: TsgcVCLValidationSummary, TsgcFMXValidationSummary (unit sgcUICore_Validation_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaValidationSummary x:Name="AvaloniaValidationSummary1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AutoHideProperty` | `bool` | `TsgcAvaloniaValidationSummary` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaValidationSummary` |
| `TitleProperty` | `string` | `TsgcAvaloniaValidationSummary` |
| `ValidatorProperty` | `TsgcAvaloniaValidator` | `TsgcAvaloniaValidationSummary` |

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHide { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcAvaloniaValidator Validator { get; set; }` | `TsgcAvaloniaValidator` |

## Events

| Event | Handler |
| --- | --- |
| `OnItemClick` | [TsgcUIValidationItemEvent](../types/TsgcUIValidationItemEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


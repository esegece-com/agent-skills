# TsgcWpfValidationSummary

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.Wpf
host: Wpf
delphi: TsgcVCLValidationSummary, TsgcFMXValidationSummary (unit sgcUICore_Validation_VCL)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfValidationSummary x:Name="WpfValidationSummary1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AutoHideProperty` | `bool` | `TsgcWpfValidationSummary` |
| `TitleProperty` | `string` | `TsgcWpfValidationSummary` |
| `ValidatorProperty` | `TsgcWpfValidator` | `TsgcWpfValidationSummary` |

## Properties

| Property | Type |
| --- | --- |
| `bool AutoHide { get; set; }` | `bool` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `string Title { get; set; }` | `string` |
| `TsgcWpfValidator Validator { get; set; }` | `TsgcWpfValidator` |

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
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


# TsgcAvaloniaPivotPrefilterBuilder

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotPrefilterBuilder x:Name="AvaloniaPivotPrefilterBuilder1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPivotPrefilterBuilder` |

## Properties

| Property | Type |
| --- | --- |
| `TsgcPivotPrefilterEditor Editor { get; }` | [TsgcPivotPrefilterEditor](../types/TsgcPivotPrefilterEditor.md) |
| `uint FrameCount { get; }` | `uint` |
| `Control InplaceEditor { get; }` | `Control` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `TsgcPivotPrefilterView View { get; }` | [TsgcPivotPrefilterView](../types/TsgcPivotPrefilterView.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelEdit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `bool CommitEdit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


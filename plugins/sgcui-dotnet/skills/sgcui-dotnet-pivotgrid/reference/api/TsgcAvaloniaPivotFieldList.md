# TsgcAvaloniaPivotFieldList

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia
delphi: TsgcVCLPivotFieldList, TsgcFMXPivotFieldList (unit sgcPivotGrid_FieldList_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotFieldList x:Name="AvaloniaPivotFieldList1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaPivotFieldList` |
| `DeferUpdateProperty` | `bool` | `TsgcAvaloniaPivotFieldList` |
| `FontSizeProperty` | `double` | `TsgcAvaloniaPivotFieldList` |
| `LayoutProperty` | `TsgcPivotFieldListLayout` | `TsgcAvaloniaPivotFieldList` |
| `PivotGridProperty` | `object` | `TsgcAvaloniaPivotFieldList` |
| `ShowFilterAreaProperty` | `bool` | `TsgcAvaloniaPivotFieldList` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPivotFieldList` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool DeferUpdate { get; set; }` | `bool` |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `double FontSize { get; set; }` | `double` |
| `uint FrameCount { get; }` | `uint` |
| `TsgcPivotFieldListLayout Layout { get; set; }` | [TsgcPivotFieldListLayout](../types/TsgcPivotFieldListLayout.md) |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcPivotBeforeFieldMoveEvent OnBeforeFieldMove { get; set; }` | [TsgcPivotBeforeFieldMoveEvent](../types/TsgcPivotBeforeFieldMoveEvent.md) |
| `TsgcPivotFieldMovedEvent OnFieldMoved { get; set; }` | [TsgcPivotFieldMovedEvent](../types/TsgcPivotFieldMovedEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `object PivotGrid { get; set; }` | `object` |
| `bool ShowFilterArea { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ApplyChanges()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


# TsgcAvaloniaDualListBox

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLDualListBox, TsgcFMXDualListBox (unit sgcEditors_VCL_DualList)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDualListBox x:Name="AvaloniaDualListBox1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AvailableCaptionProperty` | `string` | `TsgcAvaloniaDualListBox` |
| `AvailableItemsProperty` | `IList<string>` | `TsgcAvaloniaDualListBox` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaDualListBox` |
| `SelectedCaptionProperty` | `string` | `TsgcAvaloniaDualListBox` |
| `SelectedItemsProperty` | `IList<string>` | `TsgcAvaloniaDualListBox` |
| `ShowCaptionsProperty` | `bool` | `TsgcAvaloniaDualListBox` |
| `ShowFilterProperty` | `bool` | `TsgcAvaloniaDualListBox` |
| `ShowReorderButtonsProperty` | `bool` | `TsgcAvaloniaDualListBox` |
| `SortAvailableProperty` | `bool` | `TsgcAvaloniaDualListBox` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `string AvailableCaption { get; set; }` | `string` |
| `IList<string> AvailableItems { get; set; }` | `IList<string>` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorsDualList Model { get; }` | [TsgcEditorsDualList](../types/TsgcEditorsDualList.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `string SelectedCaption { get; set; }` | `string` |
| `IList<string> SelectedItems { get; set; }` | `IList<string>` |
| `bool ShowCaptions { get; set; }` | `bool` |
| `bool ShowFilter { get; set; }` | `bool` |
| `bool ShowReorderButtons { get; set; }` | `bool` |
| `bool SortAvailable { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `Moving` | `EventHandler<TsgcDualListMovingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `double GetScale()` | `double` |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `bool MoveAllToAvailable()` | `bool` |
| `bool MoveAllToSelected()` | `bool` |
| `bool MoveDown()` | `bool` |
| `bool MoveToAvailable()` | `bool` |
| `bool MoveToSelected()` | `bool` |
| `bool MoveUp()` | `bool` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |


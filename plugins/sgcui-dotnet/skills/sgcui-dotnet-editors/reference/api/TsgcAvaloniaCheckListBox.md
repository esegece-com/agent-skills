# TsgcAvaloniaCheckListBox

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors.Avalonia
host: Avalonia
delphi: TsgcVCLCheckListBox, TsgcFMXCheckListBox (unit sgcEditors_VCL_CheckList)

Add `using esegece.sgcEditors;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaCheckListBox x:Name="AvaloniaCheckListBox1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AllowGrayedProperty` | `bool` | `TsgcAvaloniaCheckListBox` |
| `CheckedIndicesProperty` | `IList<int>` | `TsgcAvaloniaCheckListBox` |
| `CheckedItemsProperty` | `IList<string>` | `TsgcAvaloniaCheckListBox` |
| `FilterProperty` | `string` | `TsgcAvaloniaCheckListBox` |
| `ItemIndexProperty` | `int` | `TsgcAvaloniaCheckListBox` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaCheckListBox` |
| `ShowCheckAllProperty` | `bool` | `TsgcAvaloniaCheckListBox` |
| `ShowFilterProperty` | `bool` | `TsgcAvaloniaCheckListBox` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AllowGrayed { get; set; }` | `bool` |
| `IList<int> CheckedIndices { get; }` | `IList<int>` |
| `IList<string> CheckedItems { get; }` | `IList<string>` |
| `string Filter { get; set; }` | `string` |
| `uint FrameCount { get; }` | `uint` |
| `int ItemIndex { get; set; }` | `int` |
| `IList<string> Items { get; set; }` | `IList<string>` |
| `int MaxFPS { get; set; }` | `int` |
| `TsgcEditorsCheckList Model { get; }` | [TsgcEditorsCheckList](../types/TsgcEditorsCheckList.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcCheckListItemCheckEvent OnItemCheck { get; set; }` | [TsgcCheckListItemCheckEvent](../types/TsgcCheckListItemCheckEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool ShowCheckAll { get; set; }` | `bool` |
| `bool ShowFilter { get; set; }` | `bool` |
| `TsgcUITextStyle TextStyle { get; set; }` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `ItemCheck` | `EventHandler<TsgcCheckListItemCheckEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `void CheckAll()` | `void` |
| `int CheckedCount()` | `int` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `bool GetChecked(int aIndex)` | `bool` |
| `bool GetItemEnabled(int aIndex)` | `bool` |
| `double GetScale()` | `double` |
| `TsgcCheckListState GetState(int aIndex)` | [TsgcCheckListState](../types/TsgcCheckListState.md) |
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SetChecked(int aIndex, bool aValue)` | `void` |
| `void SetItemEnabled(int aIndex, bool aValue)` | `void` |
| `void SetState(int aIndex, TsgcCheckListState aValue)` | `void` |
| `void UncheckAll()` | `void` |


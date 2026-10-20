# TsgcWpfGridFilterPopup

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Wpf
host: Wpf

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfGridFilterPopup x:Name="WpfGridFilterPopup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `bool Immediate { get; set; }` | `bool` |
| `TsgcUINotifyEvent OnApply { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnClearFilter { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddItem(string aCaption, int aCount, bool aChecked)` | `void` |
| `void ClearItems()` | `void` |
| `bool ItemChecked(int aIndex)` | `bool` |
| `int ItemCount()` | `int` |
| `void LoadFilter(TsgcGridColumn aColumn, TsgcGridFilterValueList aValues, TsgcGridFormatSettings aFormatSettings)` | `void` |
| `void Popup(Rect aAnchor)` | `void` |
| `void SaveFilter(TsgcGridColumnFilter aFilter)` | `void` |


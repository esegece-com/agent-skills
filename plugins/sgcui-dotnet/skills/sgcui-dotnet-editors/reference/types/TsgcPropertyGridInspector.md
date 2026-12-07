# TsgcPropertyGridInspector

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `CultureInfo Culture { get; set; }` | `CultureInfo` |
| `string FilterText { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `int MaxDepth { get; set; }` | `int` |
| `bool ReadOnly { get; set; }` | `bool` |
| `IReadOnlyList<TsgcPropertyGridRow> Roots { get; }` | `IReadOnlyList<TsgcPropertyGridRow>` |
| `object SelectedObject { get; set; }` | `object` |
| `object[] SelectedObjects { get; set; }` | `object[]` |
| `TsgcPropertyGridView View { get; set; }` | [TsgcPropertyGridView](TsgcPropertyGridView.md) |
| `int VisibleCount { get; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `Changed` | `EventHandler` |
| `FilterProperty` | `EventHandler<TsgcPropertyGridFilterEventArgs>` |
| `GetCategory` | `EventHandler<TsgcPropertyGridCategoryEventArgs>` |
| `GetCustomRows` | `EventHandler<TsgcPropertyGridCustomRowsEventArgs>` |
| `GetDescription` | `EventHandler<TsgcPropertyGridDescriptionEventArgs>` |
| `PropertyValueChanged` | `EventHandler<TsgcPropertyGridValueChangedEventArgs>` |
| `PropertyValueChanging` | `EventHandler<TsgcPropertyGridValueChangingEventArgs>` |

## Methods

| Method | Returns |
| --- | --- |
| `void Collapse(TsgcPropertyGridRow aRow)` | `void` |
| `void CollapseAll()` | `void` |
| `void Expand(TsgcPropertyGridRow aRow)` | `void` |
| `void ExpandAll()` | `void` |
| `TsgcPropertyGridRow FindRow(string aPath)` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) |
| `object GetValue(string aPath)` | `object` |
| `int IndexOfVisible(TsgcPropertyGridRow aRow)` | `int` |
| `void Rebuild()` | `void` |
| `void Refresh()` | `void` |
| `bool SetValue(string aPath, object aValue)` | `bool` |
| `bool SetValueText(string aPath, string aText)` | `bool` |
| `TsgcPropertyGridRow VisibleRow(int aIndex)` | [TsgcPropertyGridRow](TsgcPropertyGridRow.md) |


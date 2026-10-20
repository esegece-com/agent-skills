# TsgcWinFormsGridFilterPopup

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.WinForms
host: WinForms

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `void Popup(Rectangle aAnchor, double aScale)` | `void` |
| `void SaveFilter(TsgcGridColumnFilter aFilter)` | `void` |


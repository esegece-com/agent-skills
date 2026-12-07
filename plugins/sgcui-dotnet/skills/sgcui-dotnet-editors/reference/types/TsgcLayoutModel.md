# TsgcLayoutModel

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

## Properties

| Property | Type |
| --- | --- |
| `bool AlignCaptions { get; set; }` | `bool` |
| `TsgcLayoutCaptionPosition CaptionPosition { get; set; }` | [TsgcLayoutCaptionPosition](TsgcLayoutCaptionPosition.md) |
| `int CaptionSpacing { get; set; }` | `int` |
| `int CaptionWidth { get; set; }` | `int` |
| `int Columns { get; set; }` | `int` |
| `TsgcLayoutDirection Direction { get; set; }` | [TsgcLayoutDirection](TsgcLayoutDirection.md) |
| `IList<string> HiddenItems { get; }` | `IList<string>` |
| `int ItemSpacing { get; set; }` | `int` |
| `TsgcLayoutItems Items { get; }` | [TsgcLayoutItems](TsgcLayoutItems.md) |
| `TsgcUINotifyEvent OnChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `object Owner { get; }` | `object` |
| `int Padding { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcLayoutModel aSource)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Changed()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcLayoutItem FindItem(string aName)` | [TsgcLayoutItem](TsgcLayoutItem.md) |
| `void HideItem(string aName)` | `void` |
| `bool LoadFromJSON(string aJSON)` | `bool` |
| `bool MoveItem(TsgcLayoutItem aItem, TsgcLayoutItem aNewParent, int aIndex)` | `bool` |
| `string SaveToJSON()` | `string` |
| `void ShowItem(string aName)` | `void` |


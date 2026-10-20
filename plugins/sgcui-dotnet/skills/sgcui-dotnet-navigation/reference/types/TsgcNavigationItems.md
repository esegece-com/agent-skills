# TsgcNavigationItems

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcNavigationItem this[int Index] { get; set; }` | [TsgcNavigationItem](TsgcNavigationItem.md) |
| `TsgcNavigationModel Owner { get; }` | [TsgcNavigationModel](TsgcNavigationModel.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNavigationItem Add()` | [TsgcNavigationItem](TsgcNavigationItem.md) |
| `TsgcNavigationItem AddItem(string aCaption, string aGlyph, bool aIsGroup)` | [TsgcNavigationItem](TsgcNavigationItem.md) |
| `void Assign(TsgcNavigationItems Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcNavigationItem aItem)` | `int` |
| `TsgcNavigationItem Insert(int Index)` | [TsgcNavigationItem](TsgcNavigationItem.md) |


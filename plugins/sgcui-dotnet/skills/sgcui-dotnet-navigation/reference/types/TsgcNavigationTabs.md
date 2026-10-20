# TsgcNavigationTabs

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcNavigationTab this[int Index] { get; set; }` | [TsgcNavigationTab](TsgcNavigationTab.md) |
| `TsgcNavigationTabsModel Owner { get; }` | [TsgcNavigationTabsModel](TsgcNavigationTabsModel.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNavigationTab Add()` | [TsgcNavigationTab](TsgcNavigationTab.md) |
| `TsgcNavigationTab AddTab(string aCaption, string aGlyph)` | [TsgcNavigationTab](TsgcNavigationTab.md) |
| `void Assign(TsgcNavigationTabs Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcNavigationTab aItem)` | `int` |
| `int IndexOfName(string aName)` | `int` |
| `TsgcNavigationTab Insert(int Index)` | [TsgcNavigationTab](TsgcNavigationTab.md) |


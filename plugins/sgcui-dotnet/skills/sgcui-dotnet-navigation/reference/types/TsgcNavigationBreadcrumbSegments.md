# TsgcNavigationBreadcrumbSegments

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcNavigationBreadcrumbSegment this[int Index] { get; set; }` | [TsgcNavigationBreadcrumbSegment](TsgcNavigationBreadcrumbSegment.md) |
| `TsgcNavigationBreadcrumbModel Owner { get; }` | [TsgcNavigationBreadcrumbModel](TsgcNavigationBreadcrumbModel.md) |
| `int UpdateCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcNavigationBreadcrumbSegment Add()` | [TsgcNavigationBreadcrumbSegment](TsgcNavigationBreadcrumbSegment.md) |
| `TsgcNavigationBreadcrumbSegment AddSegment(string aCaption, bool aHasChildren)` | [TsgcNavigationBreadcrumbSegment](TsgcNavigationBreadcrumbSegment.md) |
| `void Assign(TsgcNavigationBreadcrumbSegments Source)` | `void` |
| `void BeginUpdate()` | `void` |
| `void Clear()` | `void` |
| `void Delete(int Index)` | `void` |
| `void EndUpdate()` | `void` |
| `int IndexOf(TsgcNavigationBreadcrumbSegment aItem)` | `int` |
| `int IndexOfName(string aName)` | `int` |


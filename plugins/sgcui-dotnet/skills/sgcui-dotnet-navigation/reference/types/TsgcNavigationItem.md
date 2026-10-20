# TsgcNavigationItem

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

## Properties

| Property | Type |
| --- | --- |
| `string Badge { get; set; }` | `string` |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string Caption { get; set; }` | `string` |
| `TsgcNavigationItems Collection { get; }` | [TsgcNavigationItems](TsgcNavigationItems.md) |
| `ICommand Command { get; set; }` | `ICommand` |
| `object CommandParameter { get; set; }` | `object` |
| `int Depth { get; set; }` | `int` |
| `bool Enabled { get; set; }` | `bool` |
| `bool Expanded { get; set; }` | `bool` |
| `string Glyph { get; set; }` | `string` |
| `string Hint { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `int Index { get; }` | `int` |
| `bool IsGroup { get; set; }` | `bool` |
| `int Level { get; }` | `int` |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `TsgcNavigationItemPlacement Placement { get; set; }` | `TsgcNavigationItemPlacement` |
| `bool Separator { get; }` | `bool` |
| `bool Shown { get; }` | `bool` |
| `long Tag { get; set; }` | `long` |
| `bool Visible { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Click()` | `void` |
| `string ToString()` | `string` |


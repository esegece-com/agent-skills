# TsgcToolbarItem

namespace: esegece.sgcToolbar
assembly: esegece.sgcToolbar

## Properties

| Property | Type |
| --- | --- |
| `string Badge { get; set; }` | `string` |
| `uint BadgeColor { get; set; }` | `uint` |
| `TsgcUIRect BoundsRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `string Caption { get; set; }` | `string` |
| `TsgcToolbarItems Collection { get; }` | [TsgcToolbarItems](TsgcToolbarItems.md) |
| `ICommand Command { get; set; }` | `ICommand` |
| `object CommandParameter { get; set; }` | `object` |
| `bool Down { get; set; }` | `bool` |
| `object DropdownMenu { get; set; }` | `object` |
| `bool Enabled { get; set; }` | `bool` |
| `string Glyph { get; set; }` | `string` |
| `int GroupIndex { get; set; }` | `int` |
| `string Hint { get; set; }` | `string` |
| `int ImageIndex { get; set; }` | `int` |
| `bool InOverflow { get; }` | `bool` |
| `int Index { get; }` | `int` |
| `TsgcToolbarItemKind Kind { get; set; }` | `TsgcToolbarItemKind` |
| `bool MirrorGlyph { get; set; }` | `bool` |
| `TsgcUINotifyEvent OnClick { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `bool Shown { get; }` | `bool` |
| `int Tag { get; set; }` | `int` |
| `bool Visible { get; set; }` | `bool` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `void Click()` | `void` |
| `bool IsButton()` | `bool` |
| `string ToString()` | `string` |


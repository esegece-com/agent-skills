# TsgcWinFormsPivotMemberPopup

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.WinForms
host: WinForms

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `Button CancelButton { get; }` | `Button` |
| `int CheckedCount { get; }` | `int` |
| `string FocusedMember { get; }` | `string` |
| `ContextMenuStrip GroupMenu { get; }` | `ContextMenuStrip` |
| `ListBox List { get; }` | `ListBox` |
| `int MemberCount { get; }` | `int` |
| `Button OKButton { get; }` | `Button` |
| `TsgcUINotifyEvent OnApply { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnGroup { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnRenameGroup { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcUINotifyEvent OnUngroup { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TextBox Search { get; }` | `TextBox` |
| `CheckBox SelectAll { get; }` | `CheckBox` |
| `int ShownCount { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Apply()` | `void` |
| `void Cancel()` | `void` |
| `void GetChecked(IList<string> aMembers)` | `void` |
| `void GetFilter(IList<string> aValues, out bool aExclude)` | `void` |
| `bool GroupChecked()` | `bool` |
| `bool IsGroup(string aMember)` | `bool` |
| `bool MemberChecked(int aIndex)` | `bool` |
| `string Members(int aIndex)` | `string` |
| `void Popup(Rectangle aAnchor, double aScale)` | `void` |
| `bool RenameFocused()` | `bool` |
| `void SetGroups(IEnumerable<string> aGroups)` | `void` |
| `void SetMemberChecked(int aIndex, bool aValue)` | `void` |
| `void SetMembers(IEnumerable<string> aMembers, IEnumerable<string> aFilter, bool aExclude)` | `void` |
| `int ShownMember(int aIndex)` | `int` |
| `void ToggleShown(int aIndex)` | `void` |
| `bool UngroupFocused()` | `bool` |


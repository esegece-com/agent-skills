# TsgcAvaloniaPivotMemberPopup

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotMemberPopup x:Name="AvaloniaPivotMemberPopup1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Properties

| Property | Type |
| --- | --- |
| `Button CancelButton { get; }` | `Button` |
| `int CheckedCount { get; }` | `int` |
| `string FocusedMember { get; }` | `string` |
| `ContextMenu GroupMenu { get; }` | `ContextMenu` |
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
| `void Popup(Control aTarget, Rect aAnchor)` | `void` |
| `bool RenameFocused()` | `bool` |
| `void SetGroups(IEnumerable<string> aGroups)` | `void` |
| `void SetMemberChecked(int aIndex, bool aValue)` | `void` |
| `void SetMembers(IEnumerable<string> aMembers, IEnumerable<string> aFilter, bool aExclude)` | `void` |
| `int ShownMember(int aIndex)` | `int` |
| `void ToggleShown(int aIndex)` | `void` |
| `bool UngroupFocused()` | `bool` |


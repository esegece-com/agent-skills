# TsgcUIAccElement

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `string AcceleratorKey { get; }` | `string` |
| `string AccessKey { get; }` | `string` |
| `string AutomationId { get; }` | `string` |
| `TsgcUIRect Bounds { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `int ChildCount { get; }` | `int` |
| `TsgcUIAccElement ContainingGrid { get; }` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `int GridColumnCount { get; }` | `int` |
| `int GridRowCount { get; }` | `int` |
| `string HelpText { get; }` | `string` |
| `int IndexInParent { get; }` | `int` |
| `bool IsAlive { get; }` | `bool` |
| `bool IsRoot { get; }` | `bool` |
| `TsgcUIAccKey Key { get; }` | [TsgcUIAccKey](TsgcUIAccKey.md) |
| `int Level { get; }` | `int` |
| `string LocalizedRole { get; }` | `string` |
| `string Name { get; }` | `string` |
| `TsgcUIAccElement Parent { get; }` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `TsgcUIAccPatterns Patterns { get; }` | [TsgcUIAccPatterns](TsgcUIAccPatterns.md) |
| `int PositionInSet { get; }` | `int` |
| `TsgcUIAccProvider Provider { get; }` | [TsgcUIAccProvider](TsgcUIAccProvider.md) |
| `TsgcUIAccRole Role { get; }` | [TsgcUIAccRole](TsgcUIAccRole.md) |
| `TsgcUIAccElement SelectionContainer { get; }` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `int SizeOfSet { get; }` | `int` |
| `TsgcUIAccStates States { get; }` | [TsgcUIAccStates](TsgcUIAccStates.md) |
| `TsgcUIAccTextProvider TextProvider { get; }` | [TsgcUIAccTextProvider](TsgcUIAccTextProvider.md) |
| `string Value { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddToSelection()` | `bool` |
| `bool CellPos(out TsgcUIAccCellPos aPos)` | `bool` |
| `TsgcUIAccElement Child(int aIndex)` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `bool Collapse()` | `bool` |
| `bool DoFocus()` | `bool` |
| `bool Expand()` | `bool` |
| `void GetHeaders(bool aColumns, List<TsgcUIAccElement> aList)` | `void` |
| `bool GetRange(out TsgcUIAccRange aRange)` | `bool` |
| `void GetSelection(List<TsgcUIAccElement> aList)` | `void` |
| `TsgcUIAccElement GridItem(int aRow, int aColumn)` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `bool Invoke()` | `bool` |
| `bool RemoveFromSelection()` | `bool` |
| `bool ScrollIntoView()` | `bool` |
| `bool Select()` | `bool` |
| `bool SetRangeValue(double aValue)` | `bool` |
| `bool SetValue(string aValue)` | `bool` |
| `bool Toggle()` | `bool` |


# TsgcGridFilterBuilderView

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `CultureInfo Culture { get; set; }` | `CultureInfo` |
| `bool EditDropDown { get; }` | `bool` |
| `bool Editing { get; }` | `bool` |
| `string EmptyText { get; set; }` | `string` |
| `TsgcUIFilterFields Fields { get; set; }` | [TsgcUIFilterFields](TsgcUIFilterFields.md) |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `TsgcUIFilterNode FocusedNode { get; set; }` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `TsgcGridFilterBuilderPart FocusedPart { get; set; }` | [TsgcGridFilterBuilderPart](TsgcGridFilterBuilderPart.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `CancelEdit` | `EventHandler` |
| `EditRequest` | `EventHandler<TsgcGridFilterBuilderEditEventArgs>` |
| `FocusChange` | `EventHandler` |
| `Invalidate` | `EventHandler` |
| `StructureChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIFilterCondition AddCondition()` | [TsgcUIFilterCondition](TsgcUIFilterCondition.md) |
| `TsgcUIFilterGroup AddGroup()` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) |
| `void BeginEdit()` | `void` |
| `double ContentHeight()` | `double` |
| `void EndEdit()` | `void` |
| `void EnsureVisible(TsgcUIFilterNode aNode)` | `void` |
| `void GetChoices(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, IList<string> aItems, out int aIndex)` | `void` |
| `bool KeyDown(int aKey, TsgcGridFilterBuilderShiftState aShift)` | `bool` |
| `bool KeyPress(char aChar)` | `bool` |
| `void MouseDown(double aX, double aY, TsgcGridFilterBuilderShiftState aShift)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY)` | `void` |
| `void MouseUp(double aX, double aY)` | `void` |
| `void MouseWheel(int aDelta)` | `void` |
| `bool MoveFocused(int aDelta)` | `bool` |
| `void Paint(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `bool PartAt(double aX, double aY, out TsgcUIFilterNode aNode, out TsgcGridFilterBuilderPart aPart)` | `bool` |
| `TsgcGridFilterBuilderEditKind PartEditKind(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | [TsgcGridFilterBuilderEditKind](TsgcGridFilterBuilderEditKind.md) |
| `TsgcUIRect PartRect(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | [TsgcUIRect](TsgcUIRect.md) |
| `string PartText(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart)` | `string` |
| `bool RemoveFocused()` | `bool` |
| `int RowCount()` | `int` |
| `TsgcUIFilterNode RowNode(int aRow)` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `int RowOf(TsgcUIFilterNode aNode)` | `int` |
| `void SelectChoice(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, int aIndex)` | `void` |
| `void SetBounds(double aWidth, double aHeight)` | `void` |
| `bool SetPartText(TsgcUIFilterNode aNode, TsgcGridFilterBuilderPart aPart, string aText)` | `bool` |


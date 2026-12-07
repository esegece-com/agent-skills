# TsgcPivotPrefilterView

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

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
| `TsgcPivotPrefilterPart FocusedPart { get; set; }` | [TsgcPivotPrefilterPart](TsgcPivotPrefilterPart.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `bool RightToLeft { get; set; }` | `bool` |
| `double ScrollY { get; set; }` | `double` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Events

| Event | Handler |
| --- | --- |
| `CancelEdit` | `EventHandler` |
| `EditRequest` | `EventHandler<TsgcPivotPrefilterEditEventArgs>` |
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
| `void GetChoices(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart, IList<string> aItems, out int aIndex)` | `void` |
| `bool KeyDown(int aKey, TsgcPivotPrefilterShiftState aShift)` | `bool` |
| `bool KeyPress(char aChar)` | `bool` |
| `void MouseDown(double aX, double aY, TsgcPivotPrefilterShiftState aShift)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double aX, double aY)` | `void` |
| `void MouseUp(double aX, double aY)` | `void` |
| `void MouseWheel(int aDelta)` | `void` |
| `bool MoveFocused(int aDelta)` | `bool` |
| `void Paint(TsgcUICanvas aCanvas, double aScale)` | `void` |
| `bool PartAt(double aX, double aY, out TsgcUIFilterNode aNode, out TsgcPivotPrefilterPart aPart)` | `bool` |
| `TsgcPivotPrefilterEditKind PartEditKind(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart)` | [TsgcPivotPrefilterEditKind](TsgcPivotPrefilterEditKind.md) |
| `TsgcUIRect PartRect(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart)` | [TsgcUIRect](TsgcUIRect.md) |
| `string PartText(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart)` | `string` |
| `bool RemoveFocused()` | `bool` |
| `int RowCount()` | `int` |
| `TsgcUIFilterNode RowNode(int aRow)` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `int RowOf(TsgcUIFilterNode aNode)` | `int` |
| `void SelectChoice(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart, int aIndex)` | `void` |
| `void SetBounds(double aWidth, double aHeight)` | `void` |
| `bool SetPartText(TsgcUIFilterNode aNode, TsgcPivotPrefilterPart aPart, string aText)` | `bool` |


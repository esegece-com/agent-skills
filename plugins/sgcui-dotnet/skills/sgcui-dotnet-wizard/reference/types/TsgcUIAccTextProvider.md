# TsgcUIAccTextProvider

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIAccTextRange DocumentRange { get; }` | `TsgcUIAccTextRange` |
| `TsgcUIAccKey Key { get; }` | [TsgcUIAccKey](TsgcUIAccKey.md) |
| `TsgcUIAccProvider Owner { get; }` | [TsgcUIAccProvider](TsgcUIAccProvider.md) |
| `TsgcUIAccTextSelectionKind SelectionKind { get; }` | `TsgcUIAccTextSelectionKind` |
| `int TextLength { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddToSelection(TsgcUIAccTextRange aRange)` | `bool` |
| `bool AttributeExtent(int aPos, TsgcUIAccTextAttribute aAttribute, out TsgcUIAccTextRange aRange)` | `bool` |
| `bool CaretActive()` | `bool` |
| `TsgcUIAccTextRange CaretRange()` | `TsgcUIAccTextRange` |
| `bool Compare(TsgcUIAccTextRange aRange, TsgcUIAccTextRange aTarget)` | `bool` |
| `int CompareEndpoints(TsgcUIAccTextRange aRange, TsgcUIAccTextEndpoint aEndpoint, TsgcUIAccTextRange aTarget, TsgcUIAccTextEndpoint aTargetEndpoint)` | `int` |
| `void ExpandToEnclosingUnit(ref TsgcUIAccTextRange aRange, TsgcUIAccTextUnit aUnit)` | `void` |
| `bool FindAttribute(TsgcUIAccTextRange aRange, TsgcUIAccTextAttribute aAttribute, object aValue, bool aBackward, out TsgcUIAccTextRange aFound)` | `bool` |
| `bool FindText(TsgcUIAccTextRange aRange, string aText, bool aBackward, bool aIgnoreCase, out TsgcUIAccTextRange aFound)` | `bool` |
| `TsgcUIAccTextAttributeState GetAttributeValue(TsgcUIAccTextRange aRange, TsgcUIAccTextAttribute aAttribute, out object aValue)` | `TsgcUIAccTextAttributeState` |
| `void GetBoundingRectangles(TsgcUIAccTextRange aRange, List<TsgcUIRect> aRects)` | `void` |
| `void GetChildren(TsgcUIAccTextRange aRange, List<TsgcUIAccKey> aKeys)` | `void` |
| `TsgcUIAccKey GetEnclosingElement(TsgcUIAccTextRange aRange)` | [TsgcUIAccKey](TsgcUIAccKey.md) |
| `void GetSelection(List<TsgcUIAccTextRange> aRanges)` | `void` |
| `string GetText(TsgcUIAccTextRange aRange, int aMaxLength)` | `string` |
| `void GetVisibleRanges(List<TsgcUIAccTextRange> aRanges)` | `void` |
| `int Move(ref TsgcUIAccTextRange aRange, TsgcUIAccTextUnit aUnit, int aCount)` | `int` |
| `void MoveEndpointByRange(ref TsgcUIAccTextRange aRange, TsgcUIAccTextEndpoint aEndpoint, TsgcUIAccTextRange aTarget, TsgcUIAccTextEndpoint aTargetEndpoint)` | `void` |
| `int MoveEndpointByUnit(ref TsgcUIAccTextRange aRange, TsgcUIAccTextEndpoint aEndpoint, TsgcUIAccTextUnit aUnit, int aCount)` | `int` |
| `void NotifySelectionChanged()` | `void` |
| `void NotifyTextChanged()` | `void` |
| `bool RangeFromChild(TsgcUIAccKey aChild, out TsgcUIAccTextRange aRange)` | `bool` |
| `TsgcUIAccTextRange RangeFromPoint(TsgcUIAccPoint aPoint)` | `TsgcUIAccTextRange` |
| `bool RemoveFromSelection(TsgcUIAccTextRange aRange)` | `bool` |
| `bool ScrollIntoView(TsgcUIAccTextRange aRange, bool aAlignToTop)` | `bool` |
| `bool Select(TsgcUIAccTextRange aRange)` | `bool` |


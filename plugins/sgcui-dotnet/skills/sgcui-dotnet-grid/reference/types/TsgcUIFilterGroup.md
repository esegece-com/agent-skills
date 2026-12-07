# TsgcUIFilterGroup

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcUIFilter Filter { get; }` | [TsgcUIFilter](TsgcUIFilter.md) |
| `int Id { get; }` | `int` |
| `TsgcUIFilterNode this[int aIndex] { get; }` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `TsgcUIFilterGroupOperator Operator { get; set; }` | [TsgcUIFilterGroupOperator](TsgcUIFilterGroupOperator.md) |
| `TsgcUIFilterGroup Parent { get; }` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcUIFilterCondition AddCondition(string aFieldName, TsgcUIFilterOperator aOperator, string aValue, string aValue2)` | [TsgcUIFilterCondition](TsgcUIFilterCondition.md) |
| `TsgcUIFilterGroup AddGroup(TsgcUIFilterGroupOperator aOperator)` | [TsgcUIFilterGroup](TsgcUIFilterGroup.md) |
| `void Assign(TsgcUIFilterNode aSource)` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `TsgcUIFilterNode Extract(TsgcUIFilterNode aNode)` | [TsgcUIFilterNode](TsgcUIFilterNode.md) |
| `int Index()` | `int` |
| `int IndexOf(TsgcUIFilterNode aNode)` | `int` |
| `void Insert(int aIndex, TsgcUIFilterNode aNode)` | `void` |
| `int Level()` | `int` |
| `void Move(int aFromIndex, int aToIndex)` | `void` |


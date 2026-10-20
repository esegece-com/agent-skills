# TsgcDiagramProps

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `string this[int aIndex] { get; }` | `string` |
| `string Text { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnChange` | `EventHandler` |
| `OnChanging` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Add(string aLine)` | `void` |
| `void Assign(TsgcDiagramProps aSource)` | `void` |
| `void Clear()` | `void` |
| `void Delete(int aIndex)` | `void` |
| `int IndexOfName(string aName)` | `int` |
| `string Names(int aIndex)` | `string` |
| `void SetValue(string aName, string aValue)` | `void` |
| `string ValueFromIndex(int aIndex)` | `string` |
| `string Values(string aName)` | `string` |


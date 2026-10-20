# TsgcGridServerRequest

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `CancellationToken CancellationToken { get; }` | `CancellationToken` |
| `bool Cancelled { get; }` | `bool` |
| `int Count { get; }` | `int` |
| `string Error { get; set; }` | `string` |
| `int First { get; }` | `int` |
| `TsgcGridServerQuery Query { get; }` | [TsgcGridServerQuery](TsgcGridServerQuery.md) |
| `int TotalCount { get; set; }` | `int` |
| `bool TotalExact { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRow(string aKey, object[] aValues)` | `void` |
| `void Complete()` | `void` |


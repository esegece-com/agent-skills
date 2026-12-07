# TsgcLightstreamerSubscription

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string BufferSize { get; set; }` | `string` |
| `string DataAdapter { get; set; }` | `string` |
| `string Group { get; set; }` | `string` |
| `string MaxFrequency { get; set; }` | `string` |
| `TsgcLightstreamerMode Mode { get; set; }` | [TsgcLightstreamerMode](TsgcLightstreamerMode.md) |
| `string Name { get; set; }` | `string` |
| `int NumFields { get; set; }` | `int` |
| `int NumItems { get; set; }` | `int` |
| `string RequestedSnapshot { get; set; }` | `string` |
| `string Schema { get; set; }` | `string` |
| `string Selector { get; set; }` | `string` |
| `int SnapshotCount { get; }` | `int` |
| `bool SnapshotReceived { get; set; }` | `bool` |
| `int SubscriptionId { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearSnapshots()` | `void` |
| `string[] GetItemSnapshot(int aItemIndex)` | `string[]` |
| `void SetItemSnapshot(int aItemIndex, string[] aFields)` | `void` |


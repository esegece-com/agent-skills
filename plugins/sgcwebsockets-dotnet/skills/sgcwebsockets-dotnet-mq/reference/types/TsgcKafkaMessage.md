# TsgcKafkaMessage

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte[] Key { get; set; }` | `byte[]` |
| `long Offset { get; set; }` | `long` |
| `int Partition { get; set; }` | `int` |
| `long Timestamp { get; set; }` | `long` |
| `string Topic { get; set; }` | `string` |
| `byte[] Value { get; set; }` | `byte[]` |

## Methods

| Method | Returns |
| --- | --- |
| `string GetKeyString()` | `string` |
| `string GetValueString()` | `string` |
| `void SetKeyString(string aKey)` | `void` |
| `void SetValueString(string aValue)` | `void` |


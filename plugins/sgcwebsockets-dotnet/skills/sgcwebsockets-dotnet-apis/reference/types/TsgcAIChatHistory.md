# TsgcAIChatHistory

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAIChatMessage this[int aIndex] { get; }` | [TsgcAIChatMessage](TsgcAIChatMessage.md) |
| `int MaxMessages { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddMessage(TsgcAIChatRole aRole, string aContent)` | `void` |
| `void AddMessage(TsgcAIChatRole aRole, string aContent, string aImageBase64, string aImageMediaType)` | `void` |
| `void Clear()` | `void` |
| `int Count()` | `int` |
| `TsgcAIChatMessage Messages(int aIndex)` | [TsgcAIChatMessage](TsgcAIChatMessage.md) |


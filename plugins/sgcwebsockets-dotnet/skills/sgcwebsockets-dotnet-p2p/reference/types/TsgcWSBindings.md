# TsgcWSBindings

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcWSBinding this[int aIndex] { get; }` | [TsgcWSBinding](TsgcWSBinding.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `string GetURL(int aIndex)` | `string` |
| `void NewBinding(string aHost, int aPort, string aParameters, bool aSSL, string aSSLHash, TwsIPVersion aIPVersion, string aCertStoreName)` | `void` |
| `void NewBinding(TsgcWSBinding aBinding)` | `void` |


# TsgcWSSignalRCore_Options

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSSignalRCore_Authentication Authentication { get; }` | [TsgcWSSignalRCore_Authentication](TsgcWSSignalRCore_Authentication.md) |
| `string Hub { get; set; }` | `string` |
| `TwsSignalRCoreProtocols Protocol { get; set; }` | [TwsSignalRCoreProtocols](TwsSignalRCoreProtocols.md) |
| `bool SkipNegotiation { get; set; }` | `bool` |
| `TwsSignalRCoreProtocolVersion Version { get; set; }` | [TwsSignalRCoreProtocolVersion](TwsSignalRCoreProtocolVersion.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(TsgcWSSignalRCore_Options source)` | `void` |
| `string GetHubString()` | `string` |
| `string GetProtocolString()` | `string` |
| `int GetVersionInteger()` | `int` |


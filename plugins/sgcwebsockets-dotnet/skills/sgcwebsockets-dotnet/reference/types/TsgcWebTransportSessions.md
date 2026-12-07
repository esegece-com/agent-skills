# TsgcWebTransportSessions

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Add(TsgcWebTransportSession aSession)` | `void` |
| `void Clear()` | `void` |
| `void ClearPendingStream(long aStreamId)` | `void` |
| `TsgcWebTransportSession FindByQuarterStreamId(long aQuarter)` | [TsgcWebTransportSession](TsgcWebTransportSession.md) |
| `TsgcWebTransportSession FindBySessionId(long aSessionId)` | [TsgcWebTransportSession](TsgcWebTransportSession.md) |
| `TsgcWebTransportStream FindStreamById(long aStreamId)` | [TsgcWebTransportStream](TsgcWebTransportStream.md) |
| `byte[] GetPendingStreamData(long aStreamId)` | `byte[]` |
| `void Remove(TsgcWebTransportSession aSession)` | `void` |
| `void SetPendingStreamData(long aStreamId, byte[] aData)` | `void` |


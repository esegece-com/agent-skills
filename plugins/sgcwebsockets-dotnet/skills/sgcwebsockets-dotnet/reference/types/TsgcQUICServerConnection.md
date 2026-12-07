# TsgcQUICServerConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool ConnectNotified { get; set; }` | `bool` |
| `bool Connected { get; set; }` | `bool` |
| `DateTime CreatedAt { get; }` | `DateTime` |
| `bool DefaultStreamAdopted { get; set; }` | `bool` |
| `string PeerIP { get; set; }` | `string` |
| `int PeerPort { get; set; }` | `int` |
| `object SSL { get; set; }` | `object` |
| `object Stream { get; set; }` | `object` |
| `List<TsgcQUICServerStream> Streams { get; }` | `List<TsgcQUICServerStream>` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcQUICServerStream AddStream(object aSSL, long aStreamId, bool aUnidirectional, bool aIncoming)` | [TsgcQUICServerStream](TsgcQUICServerStream.md) |
| `TsgcQUICServerStream FindStreamById(long aStreamId)` | [TsgcQUICServerStream](TsgcQUICServerStream.md) |
| `void RemoveStream(TsgcQUICServerStream aStream)` | `void` |


# TsgcQUICServerConnection

kind: class
unit: sgcQUIC_Server

## Overview

A single accepted QUIC connection. This is the object handed to every TsgcQUICServer event, and the handle used to send data back to that peer.

Every QUIC connection accepted by the listener is represented by one `TsgcQUICServerConnection` instance. The server creates it, owns it, and passes it as the `aConnection` parameter of OnQUICConnect, OnQUICData, OnQUICDisconnect, OnQUICException and OnQUICStreamData. You never create one yourself.

You use the connection for three things:

**1.** As the target of WriteData, which sends bytes back over the connection's default stream.

**2.** As the connection on which OpenStream creates additional server-initiated streams.

**3.** As the key for your own per-session state, because the instance is stable for the lifetime of the connection.

**Lifetime**. The instance is owned by the server's Connections list, which frees it when the peer disconnects or when Stop is called. Never free it yourself, and never keep a reference to it after OnQUICDisconnect has fired for that connection, because the object is destroyed shortly afterwards.

**Closing a connection**. There is no `Disconnect` method. Set Connected to `False` to make the server stop servicing the connection; the transport releases it on the next pass of the event loop. To drop every connection at once, call Stop.

**Threading**. The connection is created, read and destroyed on the server's background listener thread, and the events that receive it are raised on that same thread. Do not touch the VCL/FMX directly from a handler, and do not block, because the whole QUIC event loop (every connection, not just this one) stalls while a handler runs.

## Properties

| Delphi | Type |
| --- | --- |
| `SSL: PSSL` | `PSSL` |
| `Stream: PSSL` | `PSSL` |
| `PeerIP: string` | `string` |
| `PeerPort: Word` | `Word` |
| `Connected: Boolean` | `Boolean` |
| `ConnectNotified: Boolean` | `Boolean` |
| `DefaultStreamAdopted: Boolean` | `Boolean` |
| `CreatedAt: TDateTime (read-only)` | `TDateTime` |
| `Streams: TObjectList<TsgcQUICServerStream> (read-only)` | `TObjectList` |

## Methods

```pascal
function AddStream(aSSL: PSSL; aStreamId: Int64; aUnidirectional, aIncoming: Boolean): TsgcQUICServerStream;
function FindStreamById(aStreamId: Int64): TsgcQUICServerStream;
procedure RemoveStream(const aStream: TsgcQUICServerStream);
```


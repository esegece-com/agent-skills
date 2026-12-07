# TsgcWebTransportStream

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

TsgcWebTransportStream represents one bidirectional or unidirectional stream inside a WebTransport session. It is where all application data travels.

A WebTransport session carries no payload of its own. Everything you send and receive travels on a stream, and TsgcWebTransportStream is that stream. It wraps one real QUIC stream, so streams within a session are independent: a stall or a loss on one does not hold up the others, which is the head-of-line-blocking freedom QUIC exists to provide. The class is declared in the `sgcWebTransport` unit and, like TsgcWebTransportSession, it is a plain class rather than a component. You never construct one. It reaches you in one of two ways:

- **You opened it.** `Session.OpenStream` returns a stream ready to write.
- **The peer opened it.** The stream arrives as the `aStream` parameter of the session's `OnStream` event.

Either way, the Session owns the stream and frees it. Do not free it yourself.

### Two directions

Unidirectional is fixed when the stream is opened and says which kind you have:

| Kind | Header on the wire | Behaviour |
| --- | --- | --- |
| Bidirectional (`Unidirectional = False`) | `varint(0x41) + varint(SessionId)` | Both sides can write. The natural choice for request and response, or for an echo. |
| Unidirectional (`Unidirectional = True`) | `varint(0x54) + varint(SessionId)` | Only the opener can write. The receiver's copy is receive-only, so writing to it does nothing useful. |

That header is written once, by `OpenStream`, before you get the stream. Everything you pass to WriteData is pure application payload, and everything OnData gives you is pure application payload. You never see the framing.

### It is a byte stream, not a message queue

This is the single most common source of bugs. `WriteData` and `OnData` do not preserve message boundaries. QUIC delivers a stream of bytes, and one `WriteData` may surface as several `OnData` calls, or several writes may arrive coalesced into one. If your protocol has messages, frame them yourself, with a length prefix, a delimiter, or fixed-size records. The `string` overload of `WriteData` encodes to UTF-8, and short test payloads usually arrive in one piece, which makes this trap easy to miss until traffic gets real.

### Closing is a local signal

Close marks the stream closed, unregisters it from its session, and raises OnClose, so `StreamCount` drops. It does not send a QUIC FIN and does not tell the peer. Like the session's `Close`, it is guarded: calling it twice raises `OnClose` once.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool HeaderSent { get; set; }` | `bool` | Bookkeeping flag recording that the stream's WebTransport header has been written. The library manages it; applications neither read nor write it. |
| `bool IsClosed { get; }` | `bool` | |
| `TsgcWebTransportWriteEvent OnWriteBytes { get; set; }` | [TsgcWebTransportWriteEvent](TsgcWebTransportWriteEvent.md) | Transport hook. The stream's raw writer: every byte the stream sends passes through it on the way to the backing QUIC stream. |
| `TsgcWebTransportSession Session { get; }` | [TsgcWebTransportSession](TsgcWebTransportSession.md) | The WebTransport session that owns this stream. |
| `long StreamId { get; set; }` | `long` | The QUIC stream id backing this stream. The transport sets it; applications read it. |
| `bool Unidirectional { get; }` | `bool` | True when the stream carries data one way only, False when both sides can write. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnClose` | [TsgcWebTransportNotifyEvent](TsgcWebTransportNotifyEvent.md) | Fires when this stream is closed, either directly or because its session was closed. |
| `OnData` | `TsgcWebTransportStreamDataEvent` | Fires when application bytes arrive on this stream. This is how you receive everything in WebTransport. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Close()` | `void` | Unregisters the stream from its session and raises OnClose, once. A local signal only: the peer is not told. |
| `void ReceiveData(byte[] aData)` | `void` | Pushes inbound application bytes into the stream, raising OnData. The transport calls this; applications handle the event instead. |
| `void WriteData(byte[] aData)` | `void` | Writes application bytes to the stream. Two overloads: raw bytes, or a string encoded as UTF-8. |
| `void WriteData(string aData)` | `void` | Writes application bytes to the stream. Two overloads: raw bytes, or a string encoded as UTF-8. |

## Method details

### Close

Unregisters the stream from its session and raises OnClose, once. A local signal only: the peer is not told.

```csharp
void Close();
```

**Remarks**

`Close` marks the stream closed, unregisters it from its session by calling Session.RemoveStream, and then raises OnClose. The order matters: the session already reflects the new StreamCount while your `OnClose` handler runs, and FindStreamById no longer returns the stream, so no inbound data can be routed to it once it is closed.

It is worth being explicit about what it does **not** do, because the name promises more:

- it does not send a QUIC FIN or RESET_STREAM, so the peer is not told the stream ended;
- it does not close the backing QUIC stream, which stays open;
- it does not free the stream. The session keeps owning it and releases it when the session is destroyed;
- it does not block later writes. WriteData after `Close` still reaches the writer.

**It is guarded against repeat calls.** The closed flag is checked first, so calling `Close` twice raises `OnClose` exactly once, and TsgcWebTransportSession.Close is guarded the same way. This holds on Delphi, C++Builder and .NET alike, and on every stack `Close` unregisters the stream from its session before raising the event.

**Use it as your own end-of-stream marker** and hang cleanup off `OnClose`. Because nothing is sent, a peer that needs to know a stream is finished must be told by your protocol: send a sentinel message, or agree that a given exchange ends the stream. Nothing arrives at the far end when you call this.

The stream remains fully valid after `Close` returns, and stays alive until its session is destroyed, so any reference you kept to it is safe to read. There is no need to call `Session.RemoveStream` afterwards, `Close` has already done it. Closed streams are only released with the session, so if you open them continuously over a long-lived session, prefer fewer and longer-lived streams.

On .NET the managed class additionally exposes a public `IsClosed` property, set by `Close`, which lets you test whether a stream has been closed. Delphi and C++Builder keep the same flag privately and expose no equivalent.

**Example**

```csharp
stream.OnClose += (sender, e) =>
{
    // The stream is still valid here, so its state can be read
    TsgcWebTransportStream s = (TsgcWebTransportStream)sender;
    Console.WriteLine($"stream {s.StreamId} closed");
};

// The peer is NOT told, so if it needs to know, our protocol must say so
stream.WriteData("BYE");

stream.Close();   // raises OnClose once; safe to call again
```

### ReceiveData

Pushes inbound application bytes into the stream, raising OnData. The transport calls this; applications handle the event instead.

```csharp
void ReceiveData(byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `byte[]` | Raw application bytes, passed to `OnData` unchanged. The caller must have stripped the WebTransport stream header first: nothing here parses or validates the bytes. |

**Remarks**

**This is a transport integration point.** `ReceiveData` is the inbound mirror of WriteData: it raises OnData with the bytes you give it, and does nothing else. No header parsing, no buffering, no validation. Application code should handle `OnData` rather than call this.

**It expects application bytes only.** The name says "receive", but the method does not read from anywhere. It is a push: the transport, having read a QUIC stream and worked out which WebTransport stream the bytes belong to, hands them over here. Passing a raw QUIC read that still has its `0x54` or `0x41` header on the front delivers that header to your handler as if it were payload.

The HTTP/3 client and server call it on two paths, both after the demultiplexer has resolved the stream id:

- **Continuation.** More data on an already-known stream id is raw application data by definition, since the header came earlier, so it goes straight here. On a client-opened bidirectional stream this is the echo path: the server answers on the same QUIC stream with no header.
- **Trailing payload.** Bytes that arrived in the same read as a new stream's header, delivered here right after `AddIncomingStream` has raised `OnStream`. That ordering is why assigning `OnData` inside `OnStream` matters: do it later and these bytes are already gone.

There is no closed check, so `ReceiveData` raises `OnData` even on a stream that has been closed. An empty array raises `OnData` with an empty array; the library's own callers avoid that by testing the length first.

Calling it yourself from application code synthesises inbound data: the handler runs, but nothing came from the network. Useful for exercising a handler in a test, misleading anywhere else.

This member is currently available in the Delphi/C++Builder implementation only. The .NET class has an equivalent `internal ReceiveData`, which application code cannot call.

### WriteData

Writes application bytes to the stream. Two overloads: raw bytes, or a string encoded as UTF-8.

```csharp
void WriteData(byte[] aData);
void WriteData(string aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `byte[]` | Application payload, written unchanged. Nothing is added or interpreted, so this is the overload for binary protocols and for data you have already encoded. |

**Remarks**

Both overloads hand the bytes to the stream's writer, OnWriteBytes, which the transport bound to the backing QUIC stream. The WebTransport stream header was already written by `OpenStream`, so what you pass here is pure application payload. The string overload is a convenience over the byte one: it encodes to UTF-8 and calls the same path.

**This is a byte stream, not a message queue.** The single most important thing to know about `WriteData`. QUIC gives you an ordered stream of bytes with no record boundaries, so there is no guarantee that one `WriteData` becomes one OnData at the far end. Two writes may coalesce into one read, and one write may be split across several. If your protocol has messages, frame them: length prefix, delimiter, or fixed-size records. Short test strings usually arrive whole, which is exactly why this bites later, under load, rather than during development.

**It reports nothing.** No return value, no exception on failure, and no delivery confirmation. Writing to a stream whose QUIC stream failed to open, or to the receiving end of a unidirectional stream, silently goes nowhere. QUIC guarantees reliable, ordered delivery within a stream once the bytes are accepted, but if you need to know the peer processed something, your protocol must say so.

**Check the direction before writing.** You may write to any stream you opened, and to a peer-opened **bidirectional** stream, where the transport binds a writer back to the peer's QUIC stream. A peer-opened **unidirectional** stream is receive-only at your end: writing to it does nothing useful and reports no error. Guard your echo path with `if not aStream.Unidirectional`.

Writing after Close is not blocked. `Close` only sets a flag and raises `OnClose`, so a later `WriteData` still reaches the writer. Do not rely on that.

**Threading.** The write path holds no lock of its own, so serialise your own writes to a given stream. Different streams write to different QUIC streams and do not contend.

**.NET difference.** When no writer is bound, the managed `WriteData` silently discards the data, and the source says so explicitly. The behaviour matches Delphi in effect; only the mechanism differs.

**Example**

```csharp
TsgcWebTransportStream stream = session.OpenStream(false);
stream.OnData += OnStreamData;       // subscribe BEFORE writing

// Text: encoded to UTF-8 for you, with no framing added
stream.WriteData("Hello WebTransport");

// Binary: written byte for byte
byte[] raw = System.Text.Encoding.UTF8.GetBytes("{\"action\":\"ping\"}");
stream.WriteData(raw);

// Framing: because OnData does NOT preserve message boundaries, a real
// protocol prefixes each message with its length and reassembles on receipt.
static void SendMessage(TsgcWebTransportStream stream, string msg)
{
    byte[] body = System.Text.Encoding.UTF8.GetBytes(msg);
    byte[] frame = new byte[4 + body.Length];

    frame[0] = (byte)(body.Length >> 24);
    frame[1] = (byte)(body.Length >> 16);
    frame[2] = (byte)(body.Length >> 8);
    frame[3] = (byte)(body.Length);
    Buffer.BlockCopy(body, 0, frame, 4, body.Length);

    stream.WriteData(frame);
}
```


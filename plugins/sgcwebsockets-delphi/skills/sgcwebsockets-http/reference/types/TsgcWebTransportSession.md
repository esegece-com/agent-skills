# TsgcWebTransportSession

kind: class
unit: sgcWebTransport

## Overview

TsgcWebTransportSession represents one WebTransport session and owns the streams multiplexed inside it over a single HTTP/3 QUIC connection.

A WebTransport session is established by one **Extended CONNECT** request (RFC 9220) carrying `:protocol = webtransport`. TsgcWebTransportSession is the object that represents it once the handshake succeeds. It is declared in the `sgcWebTransport` unit and it is a plain class, not a component: you do not drop it on a form and you do not construct it. It reaches you in one of two ways:

- **Client.** `TsgcHTTP3Client.WebTransportConnect` returns the session on `:status = 200`, or `nil` when the server rejects it.
- **Server.** `TsgcHTTP3Server.OnWebTransportSession` hands you the session together with a `var aAccept` flag.

In both cases the session is owned by the connection's session registry, which frees it. Do not free it yourself. On the client, freeing the `TsgcHTTP3Client` releases every session it opened, and each session releases its streams.

The session multiplexes any number of TsgcWebTransportStream objects. Open one with OpenStream; streams the peer opens arrive on OnStream. The session itself carries no read or write method for application data: all payload travels on streams.

### Session identity

SessionId is the QUIC stream id of the Extended CONNECT request that created the session. It anchors the whole session on the wire: every WebTransport stream opened inside it is prefixed with `varint(0x54)` or `varint(0x41)` followed by `varint(SessionId)`, which is how the receiving side knows which session a new QUIC stream belongs to. QuarterStreamId is the same identity in the compact form the datagram layer uses, `SessionId div 4`.

### Streams only

The session exposes SendDatagram and OnDatagram, but no shipping backend can carry a datagram: `SendDatagram` raises `TsgcQUICException` rather than lose your payload silently, and `OnDatagram` never fires. See WebTransport for the full explanation. Build your protocol on streams.

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `SessionId: Int64 (read-only)` | `Int64` | QUIC stream id of the Extended CONNECT request that established this WebTransport session. |
| `QuarterStreamId: Int64 (read-only)` | `Int64` | The session identity in the compact form WebTransport datagrams use: SessionId divided by 4. |
| `StreamCount: Integer (read-only)` | `Integer` | Number of TsgcWebTransportStream objects currently open on this session. |
| `DatagramsSupported: Boolean` | `Boolean` | Declares whether the transport that owns this session can really put a WebTransport datagram on the wire. False on every shipping transport. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnWriteData: TsgcWebTransportWriteEvent` | [TsgcWebTransportWriteEvent](./TsgcWebTransportWriteEvent.md) | Transport hook. The session-level fallback writer, used only by streams that have no per-stream writer of their own. |
| `OnSendDatagramData: TsgcWebTransportWriteEvent` | [TsgcWebTransportWriteEvent](./TsgcWebTransportWriteEvent.md) | Transport hook. Receives the encoded datagram packet from SendDatagram. Bound to a no-op in every shipping configuration, which is why SendDatagram refuses to encode at all. |
| `OnOpenStream: TsgcWebTransportOpenStreamEvent` | [TsgcWebTransportOpenStreamEvent](./TsgcWebTransportOpenStreamEvent.md) | Transport hook. Lets the transport allocate the real QUIC stream backing an OpenStream call. Already assigned by the HTTP/3 client and server. |
| `OnStream: TsgcWebTransportStreamEvent` | [TsgcWebTransportStreamEvent](./TsgcWebTransportStreamEvent.md) | Fires when the peer opens a new stream inside this session. Assign OnData on the stream here, or the first bytes are lost. |
| `OnDatagram: TsgcWebTransportDatagramEvent` | [TsgcWebTransportDatagramEvent](./TsgcWebTransportDatagramEvent.md) | Would deliver an inbound WebTransport datagram payload. It never fires in any shipping configuration. |
| `OnClose: TsgcWebTransportNotifyEvent` | [TsgcWebTransportNotifyEvent](./TsgcWebTransportNotifyEvent.md) | Fires when Close is called on the session. In Delphi and C++Builder that only ever happens because your own code called it. |

## Methods

```pascal
function OpenStream(aUnidirectional: Boolean): TsgcWebTransportStream;
function AddIncomingStream(aStreamId: Int64; aUnidirectional: Boolean; const aData: TBytes): TsgcWebTransportStream;
function FindStreamById(aStreamId: Int64): TsgcWebTransportStream;
procedure SendDatagram(const aData: TBytes);
procedure DoDatagram(const aData: TBytes);
procedure RemoveStream(const aStream: TsgcWebTransportStream);
procedure Close;
```

| Methods | Description |
| --- | --- |
| `OpenStream` | Opens a new outgoing WebTransport stream, bidirectional or unidirectional, sends its stream header and returns the stream object. |
| `AddIncomingStream` | Registers a stream the peer opened, raises OnStream, and delivers any payload that arrived with it. |
| `FindStreamById` | Returns the stream registered with the given QUIC stream id, or nil when this session has no such stream. |
| `SendDatagram` | Encodes a WebTransport datagram and sends it. In every shipping configuration no transport can carry one, so it raises TsgcQUICException instead. |
| `DoDatagram` | Delivers an inbound datagram payload to OnDatagram. Nothing in the shipping HTTP/3 stack calls it. |
| `RemoveStream` | Unregisters a stream from the session's list of open streams. |
| `Close` | Closes the streams still open on the session and raises its OnClose event. |

## Method details

### OpenStream

Opens a new outgoing WebTransport stream, bidirectional or unidirectional, sends its stream header and returns the stream object.

```pascal
function OpenStream(aUnidirectional: Boolean): TsgcWebTransportStream;
```

```cpp
TsgcWebTransportStream * __fastcall OpenStream(bool aUnidirectional);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUnidirectional` | `Boolean` | `True` opens a unidirectional stream: you can write, the peer can only read. `False` opens a bidirectional stream: both sides can write, so the peer can answer on the same stream. |

**Returns:** A new TsgcWebTransportStream, already registered with the session and ready to write. The session owns it; do not free it. The method never returns `nil`.

**Remarks**

`OpenStream` performs four steps in order:

1. Creates the stream wrapper and gives it the session-level fallback writer.
2. Raises OnOpenStream, which is where the transport allocates the real QUIC stream, fills in `StreamId` and binds a per-stream writer. Both the HTTP/3 client and server assign this hook.
3. Writes the WebTransport stream header on that QUIC stream: `varint(0x54) + varint(SessionId)` for a unidirectional stream, `varint(0x41) + varint(SessionId)` for a bidirectional one, and sets `HeaderSent` to `True`.
4. Adds the stream to the session's list, so it counts in StreamCount and can be found with FindStreamById.

The header is sent once, by `OpenStream` itself. Everything you subsequently pass to `WriteData` is pure application payload.

**Assign OnData before you write.** On a bidirectional stream the peer may answer immediately, so hook `OnData` on the returned stream before the first `WriteData`. On the client, also make sure `WebTransportProcessEvents` is being pumped, or the answer will never be read.

If no transport assigned `OnOpenStream`, the stream keeps its fallback writer, `StreamId` stays `-1`, and all bytes are routed through the session-level OnWriteData writer. That models a single multiplexed transport stream and is not what the shipping HTTP/3 client and server do.

**.NET difference.** On the managed stack the session assigns the stream id itself, as a sequential counter starting from `SessionId`, and the transport hook does not overwrite it. A locally-opened stream's `StreamId` is therefore a synthetic handle on .NET, not the real QUIC stream id it is in Delphi and C++Builder. Peer-opened streams carry the real QUIC stream id on both stacks. The bytes on the wire are identical either way; only the value you can read back differs.

**Example**

```pascal
var
  oStream: TsgcWebTransportStream;
begin
  // False = bidirectional, so the server can answer on the same stream
  oStream := oSession.OpenStream(False);
  oStream.OnData := OnStreamDataEvent;    // assign BEFORE writing
  oStream.OnClose := OnStreamCloseEvent;
  oStream.WriteData('Request payload');

  memoLog.Lines.Add('bidi stream opened: id=' + IntToStr(oStream.StreamId));

  // A fire-and-forget notification channel: True = unidirectional
  with oSession.OpenStream(True) do
    WriteData('telemetry: started');
end;
```

```cpp
// false = bidirectional, so the server can answer on the same stream
TsgcWebTransportStream *oStream = oSession->OpenStream(false);
oStream->OnData = OnStreamDataEvent;    // assign BEFORE writing
oStream->OnClose = OnStreamCloseEvent;
oStream->WriteData(L"Request payload");

memoLog->Lines->Add(L"bidi stream opened: id=" + IntToStr(oStream->StreamId));

// A fire-and-forget notification channel: true = unidirectional
TsgcWebTransportStream *oNotify = oSession->OpenStream(true);
oNotify->WriteData(L"telemetry: started");
```

### AddIncomingStream

Registers a stream the peer opened, raises OnStream, and delivers any payload that arrived with it.

```pascal
function AddIncomingStream(aStreamId: Int64; aUnidirectional: Boolean; const aData: TBytes): TsgcWebTransportStream;
```

```cpp
TsgcWebTransportStream * __fastcall AddIncomingStream(long long aStreamId, bool aUnidirectional, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStreamId` | `Int64` | The QUIC stream id of the peer-opened stream. Stored in the new stream's `StreamId` so the demultiplexer can route later data to it. |
| `aUnidirectional` | `Boolean` | `True` when the peer opened a unidirectional stream (its header was `0x54`), `False` for a bidirectional one (header `0x41`). |
| `aData` | `const TBytes` | Application bytes that arrived in the same read as the stream header, with the header already stripped. Delivered to the new stream's `OnData` after `OnStream` returns. Pass an empty array when there was no trailing payload. |

**Returns:** The newly created and registered TsgcWebTransportStream. The session owns it. The method never returns `nil`.

**Remarks**

**This is a transport integration point, not an application method.** It is the inbound counterpart of OpenStream: where `OpenStream` creates a stream and writes its header, `AddIncomingStream` adopts a stream whose header has already been read and validated. The HTTP/3 client and server call it while demultiplexing the QUIC connection. Application code should handle OnStream instead, which this method raises.

The order of operations matters and is worth knowing, because it determines what is true inside your `OnStream` handler:

1. Creates the stream with the given id and direction, and gives it the session-level fallback writer.
2. Marks `HeaderSent` as `True`, because the peer already sent the header; the library must not write another one.
3. Adds it to the session's list, so it counts in StreamCount and is visible to FindStreamById straight away.
4. Raises `OnStream`, your chance to assign `OnData`.
5. If `aData` is not empty, delivers it to the stream's `OnData`.

Because step 5 follows step 4, a payload that arrived alongside the header is not lost: assign `OnData` inside `OnStream` and you will receive it. Fail to assign it there and those bytes are dropped silently.

The stream is created with the session-level fallback writer. For a peer-opened bidirectional stream, the HTTP/3 client and server replace it, right after this call returns, with a per-stream writer bound to the peer's QUIC stream, so an echo from `OnData` goes back on the same stream. Peer-opened unidirectional streams are receive-only and keep the fallback writer; writing to one is meaningless.

The method does not validate `aStreamId` against the session, nor check for a duplicate id. Callers are expected to have parsed and matched the `varint(0x54|0x41) + varint(SessionId)` header first.

This member is currently available in the Delphi/C++Builder implementation only. The .NET class has an `internal` `AddIncomingStream(long, bool)`, which application code cannot call and which takes no payload argument: on the managed stack, trailing bytes are delivered by the transport's read loop instead.

**Example**

```pascal
// What a custom QUIC transport does after parsing the WebTransport header
// off a brand-new peer-opened QUIC stream. The shipping HTTP/3 client and
// server do exactly this; applications handle OnStream instead.
var
  oSession: TsgcWebTransportSession;
  oStream: TsgcWebTransportStream;
  vEmpty: TBytes;
begin
  // vSessionId and vPayload came from the 0x54/0x41 + SessionId header
  oSession := FWebTransportSessions.FindBySessionId(vSessionId);
  if not Assigned(oSession) then
    Exit;   // header names a session we do not have

  // Register with an empty payload, so we can bind the writer BEFORE the
  // data is delivered and an echo from OnData can target this stream.
  SetLength(vEmpty, 0);
  oStream := oSession.AddIncomingStream(vStreamId, vUnidirectional, vEmpty);
  if Assigned(oStream) then
  begin
    if (vStreamId >= 0) and not vUnidirectional then
      oStream.OnWriteBytes := DoWebTransportStreamWriteBytes;
    if Length(vPayload) > 0 then
      oStream.ReceiveData(vPayload);
  end;
end;
```

```cpp
// What a custom QUIC transport does after parsing the WebTransport header
// off a brand-new peer-opened QUIC stream. The shipping HTTP/3 client and
// server do exactly this; applications handle OnStream instead.

// vSessionId and vPayload came from the 0x54/0x41 + SessionId header
TsgcWebTransportSession *oSession =
  FWebTransportSessions->FindBySessionId(vSessionId);
if (oSession == NULL)
  return;   // header names a session we do not have

// Register with an empty payload, so we can bind the writer BEFORE the
// data is delivered and an echo from OnData can target this stream.
TBytes vEmpty;
vEmpty.set_length(0);
TsgcWebTransportStream *oStream =
  oSession->AddIncomingStream(vStreamId, vUnidirectional, vEmpty);
if (oStream != NULL)
{
  if ((vStreamId >= 0) && !vUnidirectional)
    oStream->OnWriteBytes = DoWebTransportStreamWriteBytes;
  if (vPayload.Length > 0)
    oStream->ReceiveData(vPayload);
}
```

### FindStreamById

Returns the stream registered with the given QUIC stream id, or nil when this session has no such stream.

```pascal
function FindStreamById(aStreamId: Int64): TsgcWebTransportStream;
```

```cpp
TsgcWebTransportStream * __fastcall FindStreamById(long long aStreamId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStreamId` | `Int64` | The stream id to look for, matched against each stream's `StreamId`. A negative value returns `nil` without searching. |

**Returns:** The `TsgcWebTransportStream` whose `StreamId` equals `aStreamId`, or `nil` when no stream in this session matches. The stream stays owned by the session.

**Remarks**

`FindStreamById` walks the session's stream list and returns the first match. The list is guarded by a critical section, so the call is thread-safe. It searches locally-opened streams (from OpenStream) and peer-opened ones (from AddIncomingStream) alike.

The search is linear, so it costs O(n) in the number of streams the session has registered. Since StreamCount never shrinks in normal operation, a long-lived session that opens many streams will make this progressively slower. If you need a stream on a hot path, hold your own reference rather than looking it up each time.

**You rarely need this.** The HTTP/3 client and server use it internally to route inbound QUIC data to the right stream. In application code, the stream object is normally already in your hands: `OpenStream` returned it, `OnStream` passed it, or `Sender` in `OnData` is it. Reach for `FindStreamById` only when you have an id from somewhere else, such as your own correlation table or a log line.

A closed stream is still findable, because closing does not remove it from the session. Writing to a stream you get back is therefore not proof it is still usable.

**.NET difference.** The managed version is a dictionary lookup rather than a linear scan, and returns `null` when there is no match. Also note that on .NET, a locally-opened stream's `StreamId` is a synthetic counter rather than the real QUIC stream id (see OpenStream), so ids from a packet capture will only match peer-opened streams.

**Example**

```pascal
var
  oStream: TsgcWebTransportStream;
begin
  // vStreamId came from our own correlation table, not from a live object
  oStream := oSession.FindStreamById(vStreamId);
  if Assigned(oStream) then
    oStream.WriteData('continuation data')
  else
    memoLog.Lines.Add('stream ' + IntToStr(vStreamId) + ' is not in this session');
end;
```

```cpp
// vStreamId came from our own correlation table, not from a live object
TsgcWebTransportStream *oStream = oSession->FindStreamById(vStreamId);
if (oStream != NULL)
  oStream->WriteData(L"continuation data");
else
  memoLog->Lines->Add(L"stream " + IntToStr(vStreamId) +
    L" is not in this session");
```

### SendDatagram

Encodes a WebTransport datagram and sends it. In every shipping configuration no transport can carry one, so it raises TsgcQUICException instead.

```pascal
procedure SendDatagram(const aData: TBytes);
```

```cpp
void __fastcall SendDatagram(const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `const TBytes` | The application payload. The Quarter-Stream-ID prefix is prepended for you, so pass your bytes only. An empty array produces a datagram carrying just the prefix. |

**Remarks**

**Datagrams do not work, and this method tells you so.** It is documented in full because the API is public and the encoding is real, but if you are choosing a transport for unreliable messages, this is not one. Use a stream.

**In Delphi and C++Builder it raises.** `SendDatagram` first checks whether the session has a transport that can genuinely put an RFC 9221 QUIC DATAGRAM on the wire, which it learns from DatagramsSupported. No shipping transport sets that flag, so the check fails and the method raises `TsgcQUICException` with this message:

`WebTransport datagrams are not supported by the QUIC transport in use: the OpenSSL native QUIC engine does not implement the RFC 9221 DATAGRAM extension, so the datagram cannot be put on the wire. Send the data on a WebTransport stream instead (use OpenStream and Stream.WriteData).`

It raises before encoding anything, so nothing is built and nothing is handed to a writer. This is deliberate: silently losing an application payload is worse than failing loudly, and an earlier version of this method did discard the packet without a word. If a datagram-capable backend declares `DatagramsSupported`, the method instead writes `varint(SessionId div 4)`, the Quarter-Stream-ID that names this session, appends `aData`, and passes the finished packet to the session's datagram writer hook, OnSendDatagramData.

Catch `TsgcQUICException`, declared in `sgcQUIC_Classes`, if a code path of yours can reach this call. The exception is not an error report from the peer or the network, it is a refusal issued locally before any I/O happens.

**Why.** WebTransport datagrams ride on HTTP Datagrams (RFC 9297), which ride on the QUIC DATAGRAM extension (RFC 9221). WebTransport in sgcWebSockets runs on the `qmBuiltin` QUIC engine, OpenSSL's native QUIC, and that engine implements no RFC 9221 DATAGRAM path: the client side cannot write one, and the server side exposes no DATAGRAM write API at all. The alternative, pushing datagram bytes onto a reliable QUIC stream, would corrupt the HTTP/3 framing and break the connection, so the library refuses the call instead.

**.NET difference.** The managed `SendDatagram` does not raise. It discards its argument directly and returns, so a datagram is lost silently there. The underlying reason is equivalent, `System.Net.Quic` does not expose raw QUIC datagrams, and the member exists purely for API parity with Delphi. Do not rely on either behaviour across stacks: send the data on a stream.

**What to use instead.** Open a unidirectional stream per message, or push messages down one long-lived stream. You lose the unreliable, unordered, head-of-line-free character of a datagram, but streams are fully implemented and work today.

**For transport implementors.** The encode and demultiplex path in `sgcWebTransport` is complete and ready. A datagram-capable QUIC backend enables datagrams by assigning a real `OnSendDatagramData` writer, or by overriding the virtual `TsgcHTTP3Server.SendDatagram`, and by setting DatagramsSupported to `True` on each session it owns to declare that the writer really reaches the wire. Without that flag the session refuses to encode, since a bound handler alone cannot be distinguished from the shipping no-op ones. Inbound packets are delivered by calling `TsgcHTTP3ServerConnection.ProcessWebTransportDatagram`, so DoDatagram can raise OnDatagram. Nothing else in the session class needs to change.

**Example**

```pascal
var
  vData: TBytes;
begin
  vData := TEncoding.UTF8.GetBytes('ping');

  // Raises TsgcQUICException on every shipping transport, because no QUIC
  // engine here can put an RFC 9221 DATAGRAM on the wire. Nothing is encoded
  // and nothing is sent, but the payload is never lost silently either.
  try
    oSession.SendDatagram(vData);
  except
    on E: TsgcQUICException do
      memoLog.Lines.Add('datagram refused: ' + E.Message);
  end;

  // Do this instead: a unidirectional stream per message.
  with oSession.OpenStream(True) do
    WriteData('ping');
end;
```

```cpp
TBytes vData = TEncoding::UTF8->GetBytes(L"ping");

// Raises TsgcQUICException on every shipping transport, because no QUIC
// engine here can put an RFC 9221 DATAGRAM on the wire. Nothing is encoded
// and nothing is sent, but the payload is never lost silently either.
try
{
  oSession->SendDatagram(vData);
}
catch (const TsgcQUICException &E)
{
  memoLog->Lines->Add(L"datagram refused: " + E.Message);
}

// Do this instead: a unidirectional stream per message.
TsgcWebTransportStream *oStream = oSession->OpenStream(true);
oStream->WriteData(L"ping");
```

### DoDatagram

Delivers an inbound datagram payload to OnDatagram. Nothing in the shipping HTTP/3 stack calls it.

```pascal
procedure DoDatagram(const aData: TBytes);
```

```cpp
void __fastcall DoDatagram(const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `const TBytes` | The datagram's application payload, with the Quarter-Stream-ID prefix already stripped by the caller. Passed straight through to `OnDatagram`. May be empty when the datagram carried nothing but its prefix. |

**Remarks**

**This is the inbound half of a datagram path that is not connected.** `DoDatagram` raises OnDatagram when a handler is assigned, and does nothing otherwise. That is its whole body. It is the only thing that ever raises that event.

The method is public and `virtual` because it is an integration point for a QUIC transport that can receive datagrams. Its only caller anywhere in the library is `TsgcHTTP3ServerConnection.ProcessWebTransportDatagram`, which reads the leading Quarter-Stream-ID varint off an inbound datagram, looks up the matching session with `FindByQuarterStreamId`, and passes the remaining bytes here. **And nothing calls `ProcessWebTransportDatagram`**: it too is an integration point, waiting for a QUIC backend that can deliver a datagram in the first place. The chain is complete except at the very bottom, so in practice `DoDatagram` is never invoked and `OnDatagram` never fires. See SendDatagram for why the transport cannot supply datagrams.

**Note it is a Do-prefixed method that is public.** In this library the `Do` prefix normally marks a protected event dispatcher. This one is deliberately public so a transport outside the class can push a received datagram into the session. It expects the prefix to be stripped already: pass the payload, not the raw packet, or your handler will see a stray Quarter-Stream-ID varint at the front of every message.

Because it is `virtual`, a descendant can override it to filter, log, or decode inbound datagrams before the event fires. Call `inherited` to let `OnDatagram` run.

Calling `DoDatagram` yourself from application code synthesises a datagram: the handler runs, but nothing was received from the network. That is occasionally useful when testing a handler, and misleading in any other context.

This member is currently available in the Delphi/C++Builder implementation only. The .NET class exposes no equivalent: its `OnDatagram` event exists purely for API parity and is marked in source as never raised.

**Example**

```pascal
// How a datagram-capable QUIC transport would drive it. This mirrors
// TsgcHTTP3ServerConnection.ProcessWebTransportDatagram, the library's own
// (currently uncalled) integration point.
function TMyQUICTransport.RouteDatagram(const aPacket: TBytes): Boolean;
var
  oByteArray: TsgcByteArray;
  vQuarter: Int64;
  oSession: TsgcWebTransportSession;
  vPayload: TBytes;
begin
  Result := False;
  if Length(aPacket) = 0 then
    Exit;

  oByteArray := TsgcByteArray.Create(aPacket);
  try
    // The datagram names its session by Quarter-Stream-ID, not SessionId
    if not sgcWTTryReadVarint(oByteArray, vQuarter) then
      Exit;
    oSession := FWebTransportSessions.FindByQuarterStreamId(vQuarter);
    if not Assigned(oSession) then
      Exit;

    if oByteArray.HasData then
      vPayload := oByteArray.ReadRemainingBytes
    else
      SetLength(vPayload, 0);

    // Strip the prefix, then hand the payload over: this raises OnDatagram
    oSession.DoDatagram(vPayload);
    Result := True;
  finally
    oByteArray.Free;
  end;
end;
```

```cpp
// How a datagram-capable QUIC transport would drive it. This mirrors
// TsgcHTTP3ServerConnection::ProcessWebTransportDatagram, the library's own
// (currently uncalled) integration point.
bool __fastcall TMyQUICTransport::RouteDatagram(const TBytes aPacket)
{
  if (aPacket.Length == 0)
    return false;

  TsgcByteArray *oByteArray = new TsgcByteArray(aPacket);
  try
  {
    // The datagram names its session by Quarter-Stream-ID, not SessionId
    __int64 vQuarter;
    if (!sgcWTTryReadVarint(oByteArray, vQuarter))
      return false;

    TsgcWebTransportSession *oSession =
      FWebTransportSessions->FindByQuarterStreamId(vQuarter);
    if (oSession == NULL)
      return false;

    TBytes vPayload;
    if (oByteArray->HasData)
      vPayload = oByteArray->ReadRemainingBytes();
    else
      vPayload.set_length(0);

    // Strip the prefix, then hand the payload over: this raises OnDatagram
    oSession->DoDatagram(vPayload);
    return true;
  }
  __finally
  {
    delete oByteArray;
  }
}
```

### RemoveStream

Unregisters a stream from the session's list of open streams.

```pascal
procedure RemoveStream(const aStream: TsgcWebTransportStream);
```

```cpp
void __fastcall RemoveStream(TsgcWebTransportStream * const aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `const TsgcWebTransportStream` | The stream to remove. Passing `nil` is safe and does nothing. Passing a stream that belongs to a different session, or one already removed, also does nothing. |

**Remarks**

**You rarely need to call this yourself.** TsgcWebTransportStream.Close calls it for you, so a stream unregisters itself as soon as it closes. It is what makes StreamCount go down, and after it runs FindStreamById no longer returns that stream.

**It does not free the stream object.** The stream is unlinked from the list of open streams and moved to an internal list of closed streams, which owns it and releases it when the session is destroyed. Exactly one list owns a stream at any moment, so it is freed exactly once and never leaks. `aStream` therefore stays valid after the call, and so does every reference your code and the HTTP/3 demux still hold. It is safe to call from inside that stream's own `OnData` or `OnClose` handler.

Closed streams are only released when the session goes away, so a long-lived session that opens streams continuously still accumulates the closed objects, bounded by the lifetime of the QUIC connection. This is a deliberate trade: keeping the objects alive is what lets the pointers you hold stay safe. If the volume matters for your workload, prefer to open fewer, longer-lived streams.

`RemoveStream` does not close the underlying QUIC stream, does not raise `OnClose`, and does not notify the peer. It is a bookkeeping call. Call `Close` on the stream instead when your handlers need to know, since that both raises `OnClose` and unregisters the stream.

The operation is guarded by the session's critical section, so it is safe to call while another thread reads `StreamCount` or calls `FindStreamById`. Another thread holding the same stream pointer is safe too, since nothing is freed here.

This member is currently available in the Delphi/C++Builder implementation only. The .NET class has an `internal RemoveStream(long streamId)`, keyed by id rather than by object and not callable from application code; the garbage collector handles the lifetime there, so no freeing is involved.

**Example**

```pascal
// Finishing with a stream on a long-lived session.
procedure TfrmClient.FinishRequest(const aStream: TsgcWebTransportStream);
var
  oSession: TsgcWebTransportSession;
begin
  oSession := aStream.Session;

  // Close is enough: it unregisters the stream (calling RemoveStream for us)
  // and then raises OnClose. Calling RemoveStream here as well would be
  // redundant. The stream object stays valid either way.
  aStream.Close;

  memoLog.Lines.Add('streams still open: ' +
    IntToStr(oSession.StreamCount));
end;
```

```cpp
// Finishing with a stream on a long-lived session.
void __fastcall TfrmClient::FinishRequest(TsgcWebTransportStream *aStream)
{
  TsgcWebTransportSession *oSession = aStream->Session;

  // Close is enough: it unregisters the stream (calling RemoveStream for us)
  // and then raises OnClose. Calling RemoveStream here as well would be
  // redundant. The stream object stays valid either way.
  aStream->Close();

  memoLog->Lines->Add(L"streams still open: " +
    IntToStr(oSession->StreamCount));
}
```

### Close

Closes the streams still open on the session and raises its OnClose event.

```pascal
procedure Close;
```

```cpp
void __fastcall Close();
```

**Remarks**

**Close is a local teardown, not a wire teardown.** It closes every stream still open on the session, raising each stream's own `OnClose`, and then raises the session's OnClose. By the time it returns, StreamCount is `0`. It is guarded against repeat calls: the first call marks the session closed, so a second call returns at once and `OnClose` is never raised twice. The guard is set before any event runs, so calling `Close` again from inside `OnClose` is safe.

What it deliberately does not do:

- send a CLOSE_WEBTRANSPORT_SESSION capsule, close the CONNECT stream, or touch the QUIC connection;
- deregister the session from WebTransportSessions. That registry owns the session, so removing it there would free the object while its own `Close` is still running and dangle the reference WebTransportConnect handed you;
- free the session, or the stream objects it just closed. A closed stream is moved to an internal list and released with the session, so a reference you kept to it stays valid.

Use it as a local signal that your application is finished with the session, and hang your own cleanup off `OnClose`.

**To actually end the session**, drop the transport underneath it. On the client, call `TsgcHTTP3Client.Disconnect` or free the client, which tears down the QUIC connection and frees every session and stream it owns. On the server, close the QUIC connection. The session object is owned by the connection's registry either way, so never free it yourself.

Because `Close` does not free anything, the session and its streams remain valid after it returns. That said, treat a session you have closed as finished and stop writing to it.

**.NET difference.** On the managed stack the client calls `Close` for you: a background task watches the CONNECT stream, and when the server drains or drops it, that task removes the session from the registry and calls `Close`. So on .NET `OnClose` can fire without you asking, signalling that the peer ended the session. In Delphi and C++Builder nothing calls `Close` on your behalf, so `OnClose` fires only when your own code calls it. The teardown itself matches on every stack: `Close` closes the session's open streams, so `StreamCount` falls to `0`, and it is guarded against repeat calls, so `OnClose` is raised at most once.

**Example**

```pascal
procedure TfrmClient.btnDisconnectClick(Sender: TObject);
begin
  tmrPump.Enabled := False;

  // Notify our own handler that we are finished with the session.
  if Assigned(FSession) then
    FSession.Close;   // closes its open streams, then raises OnClose

  // This is what actually ends the session: dropping the QUIC connection.
  FClient.Disconnect;
  FSession := nil;    // owned by the client, do not free
  FStream := nil;     // owned by the session, do not free
end;

procedure TfrmClient.OnSessionClose(Sender: TObject);
begin
  memoLog.Lines.Add('session closed, releasing application state');
end;
```

```cpp
void __fastcall TfrmClient::btnDisconnectClick(TObject *Sender)
{
  tmrPump->Enabled = false;

  // Notify our own handler that we are finished with the session.
  if (FSession != NULL)
    FSession->Close();   // closes its open streams, then raises OnClose

  // This is what actually ends the session: dropping the QUIC connection.
  FClient->Disconnect();
  FSession = NULL;   // owned by the client, do not free
  FStream = NULL;    // owned by the session, do not free
}

void __fastcall TfrmClient::OnSessionClose(TObject *Sender)
{
  memoLog->Lines->Add(L"session closed, releasing application state");
}
```


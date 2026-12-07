# TsgcQUICServerStream

kind: class
unit: sgcQUIC_Server

## Overview

Wraps one additional QUIC stream on a connection, besides the default data stream.

A QUIC connection multiplexes many independent streams. TsgcQUICServerConnection keeps its first peer-opened bidirectional stream as a single default data stream, the one WriteData writes to. Every **other** stream on the connection, whether opened by the peer or by the server, is tracked as a `TsgcQUICServerStream` in the connection's `Streams` list.

You obtain an instance in one of two ways:

**1.** Call OpenStream to create a server-initiated stream. It returns the wrapper.

**2.** Call `aConnection.FindStreamById(aStreamId)` with the stream id reported by OnQUICStreamData, to get the wrapper for a stream the peer opened.

Pass the wrapper to WriteStreamData to send bytes on that specific stream.

**Lifetime**. The wrapper is owned by the connection's `Streams` list and frees its OpenSSL stream handle when destroyed. Never free it yourself. The transport removes and frees a stream when the peer concludes it or it errors, so do not cache the reference across events, look it up by id with `FindStreamById` instead.

**Additional streams are only tracked in multi-stream mode.** A plain QUIC server ignores extra peer streams unless AlwaysMultiStream is `True`. TsgcHTTP3Server sets it for you, because HTTP/3 needs the peer's control and QPACK streams.

## Properties

| Delphi | Type |
| --- | --- |
| `SSL: PSSL` | `PSSL` |
| `StreamId: Int64` | `Int64` |
| `Unidirectional: Boolean` | `Boolean` |
| `Incoming: Boolean` | `Boolean` |


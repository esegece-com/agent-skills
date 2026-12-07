# TsgcTURNClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcTURNClient component.

**TsgcTURNClient** is the client that implements the TURN protocol and allows you to send allocation requests to TURN servers. The client inherits from STUN Client, so all methods supported by STUN client are already supported by TURN Client.

### Basic usage

Usually TURN servers run on UDP port 3478 and don't require authentication, so in order to send a TURN request, fill the server properties to allow the client know where connect and Handle the events where the component will receive the response from server.

Configure the server

- Host: the IP or DNS name of the server, example: turn.sgcwebsockets.com
- Port: the listening Server port, example: 3478

Call the method **Allocate**, to send a request to allocate an IP Address and a Port to the TURN server.

Handle the events

- If the server returns a successful response, the event **OnTURNAllocateSuccess** will be called and you can access to the Allocation information reading the **aAllocation** object.
- If the server returns an error, the event **OnSTUNResponseError** will be called and you can access the Error Code and Reason reading the **aError** object.

```csharp
    TsgcTURNClient oTURN = new TsgcTURNClient();
    oTURN.Host = "turn.sgcwebsockets.com";
    oTURN.Port = 3478;
    oTURN.Allocate();

    private void OnTURNAllocate(Component Sender, const TsgcSocketConnection aSocket,
      const TsgcSTUN_Message aMessage, const TsgcTURN_ResponseAllocation aAllocation)
    {
      DoLog("Relayed IP: " + aAllocation.RelayedIP + ". Relayed Port: " + aAllocation.RelayedPort.ToString());
    }

    private void OnSTUNResponseError(Component Sender, const TsgcSTUN_Message aMessage,
    const TsgcSTUN_ResponseError aError)
    {
      DoLog("Error: " + aError.Code.ToString() + " " + aError.Reason);
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcTURNClient_Allocation Allocation { get; set; }` | [TsgcTURNClient_Allocation](../types/TsgcTURNClient_Allocation.md) | |
| `string Host { get; set; }` | `string` | IP address or DNS name of the TURN server to which the client sends Allocate and related requests. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Address family used to resolve the TURN server; defaults to IPv4. |
| `string LastError { get; }` | `string` | |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | Saves every STUN/TURN message sent or received to a file for debugging. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Selects how threaded events are synchronized with the main VCL/FMX thread. |
| `int Port { get; set; }` | `int` | Listening port of the TURN server; defaults to 3478 as defined by RFC 5766. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcSTUNPRetransmissionClient_Options RetransmissionOptions { get; set; }` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | UDP retransmission settings (RTO and MaxRetries) used to resend TURN requests when no response arrives. |
| `TsgcSTUNClient_Options STUNOptions { get; set; }` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | Inherited STUN options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `TsgcTURNClient_Options TURNOptions { get; set; }` | [TsgcTURNClient_Options](../types/TsgcTURNClient_Options.md) | TURN-specific options: Allocation lifetime, long-term credentials, AutoRefresh and data-channel behaviour. |
| `TsgcSTUNTransport Transport { get; set; }` | [TsgcSTUNTransport](../types/TsgcSTUNTransport.md) | Transport used to connect to the TURN server: UDP, TCP or TLS. Default is UDP. |
| `string Version { get; }` | `string` | Read-only build version of the sgcWebSockets component library. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDTLSRead` | [TsgcSTUNDTLSReadEvent](../types/TsgcSTUNDTLSReadEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSTUNBeforeSend` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) | Fires just before a STUN/TURN message is sent to the server, allowing last-minute inspection or modification. |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | Fires when a transport, parsing or timeout exception occurs while processing a STUN/TURN message. |
| `OnSTUNResponseError` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) | Fires when the server returns an error response (for example 401 Unauthorized or 437 Allocation Mismatch). |
| `OnSTUNResponseSuccess` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) | Fires when the server returns a success response to any STUN or TURN request. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Allocate()` | `void` | Sends an ALLOCATE request to the TURN server to reserve a relayed transport address. |
| `void ChannelBind(string aPeerIP, int aPeerPort)` | `void` | Binds a 16-bit channel number (0x4000-0x7FFF) to a peer for low-overhead ChannelData exchange. |
| `void Clear()` | `void` | Resets the client state, releasing cached allocation, permissions and channel bindings. |
| `void Close()` | `void` | |
| `void CreatePermission(string aPeerIP)` | `void` | Installs a 5-minute permission that allows a specific peer IP to reach the relayed transport address. |
| `void Dispose()` | `void` | |
| `bool GetLocalSocketBinding(out string aIPAddress, out int aPort)` | `bool` | |
| `void QueueClear()` | `void` | |
| `void Refresh(int aLifetime)` | `void` | Sends a REFRESH request to extend (or end) the current allocation lifetime. |
| `bool SendBindingRequest(string aHost, int aPort)` | `bool` | |
| `void SendChannelData(int aChannelID, string aData)` | `void` | Sends a datagram to a peer using a bound channel, producing a smaller ChannelData message. |
| `void SendChannelData(int aChannelID, byte[] aData)` | `void` | Sends a datagram to a peer using a bound channel, producing a smaller ChannelData message. |
| `void SendIndication(string aPeerIP, int aPeerPort, string aData)` | `void` | Sends a datagram to a peer wrapped in a SEND Indication (requires an active permission). |
| `void SendIndication(string aPeerIP, int aPeerPort, byte[] aData)` | `void` | Sends a datagram to a peer wrapped in a SEND Indication (requires an active permission). |
| `bool SendRequest()` | `bool` | Inherited generic STUN request used to send a Binding Request over the TURN transport. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void WriteData(byte[] aBytes)` | `void` | Writes raw bytes directly on the underlying TURN transport; used for custom payloads and diagnostics. |
| `void WriteData(string aIPAddress, int aPort, byte[] aBytes)` | `void` | Writes raw bytes directly on the underlying TURN transport; used for custom payloads and diagnostics. |

## Method details

### Allocate

Sends an ALLOCATE request to the TURN server to reserve a relayed transport address.

```csharp
void Allocate();
```

**Remarks**

Sends an ALLOCATE request (RFC 5766 section 6) asking the TURN server to reserve a relayed transport address that peers can use to reach this client. The request honours TURNOptions.Allocation.Lifetime, the authentication block and the requested address family derived from IPVersion.

On success the server returns the relayed IP and port, which are reported in the OnTURNAllocate event and cached in the `Allocation` property. On failure (typically 401 Unauthorized followed by a signed retry, or 437 Allocation Mismatch) the OnSTUNResponseError event fires.

### ChannelBind

Binds a 16-bit channel number (0x4000-0x7FFF) to a peer for low-overhead ChannelData exchange.

```csharp
void ChannelBind(string aPeerIP, int aPeerPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `string` | IP address of the peer to bind the channel to. |
| `aPeerPort` | `int` | UDP port of the peer to bind the channel to. |

**Remarks**

Sends a ChannelBind request (RFC 5766 section 11). The TURN server allocates a fresh channel number in the reserved range `0x4000`-`0x7FFF` and associates it with the peer transport address, also installing an implicit permission. Subsequent traffic can then use the compact ChannelData framing (4-byte header) via SendChannelData instead of the heavier SEND Indication (36+ byte header).

Channel bindings last 10 minutes and must be refreshed to stay alive; when `TURNOptions.AutoRefresh.Channels` is enabled the component reissues ChannelBind automatically. On success the event OnTURNChannelBind fires with the assigned channel number.

### Clear

Resets the client state, releasing cached allocation, permissions and channel bindings.

```csharp
void Clear();
```

**Remarks**

Empties the internal caches that track the current allocation (relayed IP/port, lifetime, nonce), the active permissions and the channel bindings, and stops the AutoRefresh timer. The method does not send DEALLOCATE to the server; call `Refresh(0)` first if you want the relay released cleanly.

Use Clear after a connection-level error or when reconfiguring the component against a different TURN server to ensure a fresh authentication handshake on the next Allocate.

### CreatePermission

Installs a 5-minute permission that allows a specific peer IP to reach the relayed transport address.

```csharp
void CreatePermission(string aPeerIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `string` | IP address of the peer that is allowed to send traffic to the relayed transport address. If a permission already exists for this IP the server refreshes it. |

**Remarks**

Sends a CreatePermission request (RFC 5766 section 9). Permissions are bound to a peer IP address only (port is ignored) and expire 300 seconds after installation unless refreshed. Datagrams arriving on the relay from a peer without an active permission or bound channel are silently dropped by the TURN server.

On success the event OnTURNCreatePermission fires. When `TURNOptions.AutoRefresh.Permissions` is enabled the component reinstalls permissions automatically before they expire.

### Refresh

Sends a REFRESH request to extend (or end) the current allocation lifetime.

```csharp
void Refresh(int aLifetime);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aLifetime` | `int` | Requested lifetime in seconds. Pass `0` to terminate the current allocation immediately; pass any positive value to extend it. |

**Remarks**

Sends a REFRESH request (RFC 5766 section 7) against the current allocation. The server validates authentication and returns the accepted lifetime in the response; the event OnTURNRefresh fires when the refresh is granted.

When `TURNOptions.AutoRefresh.Allocations` is enabled the component issues Refresh automatically before expiration, so calling this method manually is usually only needed to override the cadence or to deallocate with `aLifetime = 0`.

### SendChannelData

Sends a datagram to a peer using a bound channel, producing a smaller ChannelData message.

```csharp
void SendChannelData(int aChannelID, string aData);
void SendChannelData(int aChannelID, byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannelID` | `int` | Channel number previously assigned by a successful ChannelBind (range `0x4000`-`0x7FFF`). |
| `aData` | `string` | Text payload to relay; converted to UTF-8 bytes before being framed as ChannelData. |

**Remarks**

Sends a ChannelData message (RFC 5766 section 11.5). The 4-byte ChannelData header (2 bytes channel + 2 bytes length) is much smaller than the 36+ byte SEND Indication header, which makes channels the preferred option for high-rate media such as RTP or DTLS.

Binary-payload variant of ChannelData. Use this overload for media packets or any content where a text encoding round-trip would corrupt the data. The payload is padded to a 4-byte boundary on the wire as required by RFC 5766.

### SendIndication

Sends a datagram to a peer wrapped in a SEND Indication (requires an active permission).

```csharp
void SendIndication(string aPeerIP, int aPeerPort, string aData);
void SendIndication(string aPeerIP, int aPeerPort, byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `string` | IP address of the destination peer (must have an active permission). |
| `aPeerPort` | `int` | UDP port of the destination peer. |
| `aData` | `string` | Text payload to relay; converted to UTF-8 bytes before being wrapped in the SEND Indication. |

**Remarks**

Wraps the payload in a SEND Indication (RFC 5766 section 10) and forwards it through the allocation to the specified peer. SEND Indications are unreliable and require that a prior CreatePermission has installed a permission for `aPeerIP`; otherwise the server drops the message.

Binary-payload variant of the SEND Indication. Use this overload for non-text content (media, serialized packets, encrypted blobs) where the `string` form would corrupt the data with an encoding round-trip. Like the string overload, an active permission is required for `aPeerIP`.

### SendRequest

Inherited generic STUN request used to send a Binding Request over the TURN transport.

```csharp
bool SendRequest();
```

**Returns:** True when the request was successfully handed off to the transport for sending; False if the socket could not be opened. (`bool`)

**Remarks**

Inherited from TsgcSTUNClient. Sends a plain STUN Binding Request (RFC 5389) to the configured Host using the same socket that carries TURN traffic. This is useful when the TURN server also doubles as a STUN server (common with coturn) and the application wants to discover its reflexive transport address without opening a second connection.

The response surfaces through the standard OnSTUNResponseSuccess or OnSTUNResponseError events.

### WriteData

Writes raw bytes directly on the underlying TURN transport; used for custom payloads and diagnostics.

```csharp
void WriteData(byte[] aBytes);
void WriteData(string aIPAddress, int aPort, byte[] aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aBytes` | `byte[]` | Bytes to write verbatim on the transport to the configured Host/Port. |
| `aIPAddress` | `string` | Destination IP address; useful when the UDP socket talks to multiple endpoints. |
| `aPort` | `int` | Destination UDP port. |

**Remarks**

Low-level escape hatch that writes the byte array directly on the socket connected to the TURN server without any STUN/TURN framing. Intended for diagnostics, custom attribute experiments and for replaying captured traces. Typical applications should use SendIndication or SendChannelData instead.

Variant that targets an explicit destination instead of the configured Host/Port. Used internally when the allocation needs to address a different server (for example after a 300 Try Alternate redirect) and exposed here for advanced scenarios such as hairpinning tests.


# TsgcTURNClient

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    oTURN := TsgcTURNClient.Create(nil);
    oTURN.Host := 'turn.sgcwebsockets.com';
    oTURN.Port := 3478;
    oTURN.Allocate;

    procedure OnTURNAllocate(Sender: TObject; const aSocket: TsgcSocketConnection;
      const aMessage: TsgcSTUN_Message; const aAllocation: TsgcTURN_ResponseAllocation);
    begin
      DoLog('Relayed IP: ' + aAllocation.RelayedIP + '. Relayed Port: ' + IntToStr(aAllocation.RelayedPort));
    end;

    procedure OnSTUNResponseError(Sender: TObject; const aMessage: TsgcSTUN_Message;
    const aError: TsgcSTUN_ResponseError);
    begin
      DoLog('Error: ' + IntToStr(aError.Code) + ' ' + aError.Reason);
    end;
```

```cpp
    TsgcTURNClient oTURN = new TsgcTURNClient(this);
    oTURN->Host = "turn.sgcwebsockets.com";
    oTURN->Port = 3478;
    oTURN->Allocate();

    private void OnTURNAllocate(TObject *Sender, const TsgcSocketConnection *aSocket,
      const TsgcSTUN_Message *aMessage, const TsgcTURN_ResponseAllocation *aAllocation)
    {
      DoLog("Relayed IP: " + aAllocation->RelayedIP + ". Relayed Port: " + IntToStr(aAllocation->RelayedPort));
    }

    private void OnSTUNResponseError(TObject *Sender, const TsgcSTUN_Message *aMessage,
    const TsgcSTUN_ResponseError *aError)
    {
      DoLog("Error: " + IntToStr(aError->Code) + " " + aError->Reason);
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: string` | `string` | `__property UnicodeString Host;` | IP address or DNS name of the TURN server to which the client sends Allocate and related requests. |
| `Port: Integer` | `Integer` | `__property int Port;` | Listening port of the TURN server; defaults to 3478 as defined by RFC 5766. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family used to resolve the TURN server; defaults to IPv4. |
| `RetransmissionOptions: TsgcSTUNPRetransmissionClient_Options` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | `__property TsgcSTUNPRetransmissionClient_Options * RetransmissionOptions;` | UDP retransmission settings (RTO and MaxRetries) used to resend TURN requests when no response arrives. |
| `STUNOptions: TsgcSTUNClient_Options` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | `__property TsgcSTUNClient_Options * STUNOptions;` | Inherited STUN options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `Transport: TsgcStunTransport` | [TsgcStunTransport](../types/TsgcSTUNTransport.md) | `__property TsgcStunTransport Transport;` | Transport used to connect to the TURN server: UDP, TCP or TLS. Default is UDP. |
| `LogFile: TsgcSTUNLogFile` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | `__property TsgcSTUNLogFile * LogFile;` | Saves every STUN/TURN message sent or received to a file for debugging. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Selects how threaded events are synchronized with the main VCL/FMX thread. |
| `TURNOptions: TsgcTURNClient_Options` | [TsgcTURNClient_Options](../types/TsgcTURNClient_Options.md) | `__property TsgcTURNClient_Options * TURNOptions;` | TURN-specific options: Allocation lifetime, long-term credentials, AutoRefresh and data-channel behaviour. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only build version of the sgcWebSockets component library. |
| `Allocation: TsgcTURNClient_Allocation` | [TsgcTURNClient_Allocation](../types/TsgcTURNClient_Allocation.md) | `__property TsgcTURNClient_Allocation * Allocation;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSTUNException: TsgcSTUNExceptionEvent` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | `__property TsgcSTUNExceptionEvent OnSTUNException;` | Fires when a transport, parsing or timeout exception occurs while processing a STUN/TURN message. |
| `OnSTUNResponseError: TsgcSTUNResponseErrorEvent` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) | `__property TsgcSTUNResponseErrorEvent OnSTUNResponseError;` | Fires when the server returns an error response (for example 401 Unauthorized or 437 Allocation Mismatch). |
| `OnSTUNResponseSuccess: TsgcSTUNResponseSuccessEvent` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) | `__property TsgcSTUNResponseSuccessEvent OnSTUNResponseSuccess;` | Fires when the server returns a success response to any STUN or TURN request. |
| `OnSTUNBeforeSend: TsgcSTUNBeforeSendEvent` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) | `__property TsgcSTUNBeforeSendEvent OnSTUNBeforeSend;` | Fires just before a STUN/TURN message is sent to the server, allowing last-minute inspection or modification. |
| `OnTURNAllocate: TsgcTURNAllocateEvent` | [TsgcTURNAllocateEvent](../types/TsgcTURNAllocateEvent.md) | `__property TsgcTURNAllocateEvent OnTURNAllocate;` | Fires after a successful ALLOCATE response; exposes the relayed IP address and port assigned by the server. |
| `OnTURNRefresh: TsgcTURNRefreshEvent` | [TsgcTURNRefreshEvent](../types/TsgcTURNRefreshEvent.md) | `__property TsgcTURNRefreshEvent OnTURNRefresh;` | Fires after a successful REFRESH response, reporting the new allocation lifetime. |
| `OnTURNCreatePermission: TsgcTURNCreatePermissionEvent` | [TsgcTURNCreatePermissionEvent](../types/TsgcTURNCreatePermissionEvent.md) | `__property TsgcTURNCreatePermissionEvent OnTURNCreatePermission;` | Fires after a successful CreatePermission response for the requested peer IP. |
| `OnTURNChannelBind: TsgcTURNChannelBindEvent` | [TsgcTURNChannelBindEvent](../types/TsgcTURNChannelBindEvent.md) | `__property TsgcTURNChannelBindEvent OnTURNChannelBind;` | Fires after a successful ChannelBind response; exposes the channel number assigned to the peer. |
| `OnTURNChannelData: TsgcTURNDataChannelEvent` | [TsgcTURNDataChannelEvent](../types/TsgcTURNDataChannelEvent.md) | `__property TsgcTURNDataChannelEvent OnTURNChannelData;` | Fires when the client receives a ChannelData message relayed from a peer bound to a channel. |
| `OnTURNDataIndication: TsgcTURNDataIndicationEvent` | [TsgcTURNDataIndicationEvent](../types/TsgcTURNDataIndicationEvent.md) | `__property TsgcTURNDataIndicationEvent OnTURNDataIndication;` | Fires when the client receives a DATA Indication relayed from a peer that has no bound channel. |
| `OnTURNICMPIndication: TsgcTURNICMPIndicationEvent` | [TsgcTURNICMPIndicationEvent](../types/TsgcTURNICMPIndicationEvent.md) | `__property TsgcTURNICMPIndicationEvent OnTURNICMPIndication;` | Fires when the server forwards an ICMP error received from a peer (for example unreachable or TTL exceeded). |
| `OnSTUNUnknownMessage: TsgcSTUNUnknownMessageEvent` | [TsgcSTUNUnknownMessageEvent](../types/TsgcSTUNUnknownMessageEvent.md) | `__property TsgcSTUNUnknownMessageEvent OnSTUNUnknownMessage;` |  |
| `OnDTLSRead: TsgcSTUNDTLSReadEvent` | [TsgcSTUNDTLSReadEvent](../types/TsgcSTUNDTLSReadEvent.md) | `__property TsgcSTUNDTLSReadEvent OnDTLSRead;` |  |

## Methods

Delphi

```pascal
procedure Allocate;
procedure Refresh(aLifetime: Cardinal);
procedure SendIndication(const aPeerIP: string; aPeerPort: Word; const aData: string);
procedure SendIndication(const aPeerIP: string; aPeerPort: Word; const aData: TBytes);
procedure SendChannelData(const aChannelID: Word; const aData: string);
procedure SendChannelData(const aChannelID: Word; const aData: TBytes);
procedure ChannelBind(const aPeerIP: string; aPeerPort: Word);
procedure CreatePermission(const aPeerIP: string);
procedure Clear;
function SendRequest: Boolean;
function SendBindingRequest(const aHost: string; aPort: Integer): Boolean;
function GetLocalSocketBinding(var aIPAddress: string; var aPort: Word): Boolean;
procedure WriteData(const aBytes: TBytes);
procedure WriteData(const aIPAddress: string; aPort: Word; const aBytes: TBytes);
```

C++Builder

```cpp
void __fastcall Allocate();
void __fastcall Refresh(unsigned int aLifetime);
void __fastcall SendIndication(const UnicodeString aPeerIP, unsigned short aPeerPort, const UnicodeString aData);
void __fastcall SendIndication(const UnicodeString aPeerIP, unsigned short aPeerPort, const System::DynamicArray<System::Byte> aData);
void __fastcall SendChannelData(const unsigned short aChannelID, const UnicodeString aData);
void __fastcall SendChannelData(const unsigned short aChannelID, const System::DynamicArray<System::Byte> aData);
void __fastcall ChannelBind(const UnicodeString aPeerIP, unsigned short aPeerPort);
void __fastcall CreatePermission(const UnicodeString aPeerIP);
void __fastcall Clear();
bool __fastcall SendRequest();
bool __fastcall SendBindingRequest(const UnicodeString aHost, int aPort);
bool __fastcall GetLocalSocketBinding(UnicodeString &aIPAddress, unsigned short &aPort);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
```

| Methods | Description |
| --- | --- |
| `Allocate` | Sends an ALLOCATE request to the TURN server to reserve a relayed transport address. |
| `Refresh` | Sends a REFRESH request to extend (or end) the current allocation lifetime. |
| `SendIndication` | Sends a datagram to a peer wrapped in a SEND Indication (requires an active permission). |
| `SendChannelData` | Sends a datagram to a peer using a bound channel, producing a smaller ChannelData message. |
| `ChannelBind` | Binds a 16-bit channel number (0x4000-0x7FFF) to a peer for low-overhead ChannelData exchange. |
| `CreatePermission` | Installs a 5-minute permission that allows a specific peer IP to reach the relayed transport address. |
| `Clear` | Resets the client state, releasing cached allocation, permissions and channel bindings. |
| `SendRequest` | Inherited generic STUN request used to send a Binding Request over the TURN transport. |
| `WriteData` | Writes raw bytes directly on the underlying TURN transport; used for custom payloads and diagnostics. |

## Method details

### Allocate

Sends an ALLOCATE request to the TURN server to reserve a relayed transport address.

```pascal
procedure Allocate;
```

```cpp
void __fastcall Allocate();
```

**Remarks**

Sends an ALLOCATE request (RFC 5766 section 6) asking the TURN server to reserve a relayed transport address that peers can use to reach this client. The request honours TURNOptions.Allocation.Lifetime, the authentication block and the requested address family derived from IPVersion.

On success the server returns the relayed IP and port, which are reported in the OnTURNAllocate event and cached in the `Allocation` property. On failure (typically 401 Unauthorized followed by a signed retry, or 437 Allocation Mismatch) the OnSTUNResponseError event fires.

**Example**

```pascal
oTURN := TsgcTURNClient.Create(nil);
oTURN.Host := 'turn.sgcwebsockets.com';
oTURN.Port := 3478;
oTURN.TURNOptions.Authentication.Username := 'user';
oTURN.TURNOptions.Authentication.Password := 'secret';
oTURN.Allocate;
```

### Refresh

Sends a REFRESH request to extend (or end) the current allocation lifetime.

```pascal
procedure Refresh(aLifetime: Cardinal);
```

```cpp
void __fastcall Refresh(unsigned int aLifetime);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aLifetime` | `Cardinal` | Requested lifetime in seconds. Pass `0` to terminate the current allocation immediately; pass any positive value to extend it. |

**Remarks**

Sends a REFRESH request (RFC 5766 section 7) against the current allocation. The server validates authentication and returns the accepted lifetime in the response; the event OnTURNRefresh fires when the refresh is granted.

When `TURNOptions.AutoRefresh.Allocations` is enabled the component issues Refresh automatically before expiration, so calling this method manually is usually only needed to override the cadence or to deallocate with `aLifetime = 0`.

**Example**

```pascal
// Extend the allocation for another 600 seconds.
oTURN.Refresh(600);

// Release the allocation immediately.
oTURN.Refresh(0);
```

### SendIndication

Sends a datagram to a peer wrapped in a SEND Indication (requires an active permission).

```pascal
procedure SendIndication(const aPeerIP: string; aPeerPort: Word; const aData: string);
procedure SendIndication(const aPeerIP: string; aPeerPort: Word; const aData: TBytes);
```

```cpp
void __fastcall SendIndication(const UnicodeString aPeerIP, unsigned short aPeerPort, const UnicodeString aData);
void __fastcall SendIndication(const UnicodeString aPeerIP, unsigned short aPeerPort, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `const string` | IP address of the destination peer (must have an active permission). |
| `aPeerPort` | `Word` | UDP port of the destination peer. |
| `aData` | `const string` | Text payload to relay; converted to UTF-8 bytes before being wrapped in the SEND Indication. |

**Remarks**

Wraps the payload in a SEND Indication (RFC 5766 section 10) and forwards it through the allocation to the specified peer. SEND Indications are unreliable and require that a prior CreatePermission has installed a permission for `aPeerIP`; otherwise the server drops the message.

Binary-payload variant of the SEND Indication. Use this overload for non-text content (media, serialized packets, encrypted blobs) where the `string` form would corrupt the data with an encoding round-trip. Like the string overload, an active permission is required for `aPeerIP`.

**Example**

```pascal
oTURN.CreatePermission('203.0.113.25');
oTURN.SendIndication('203.0.113.25', 49200, 'hello');
```

```pascal
var
  vPayload: TBytes;
begin
  SetLength(vPayload, 4);
  vPayload[0] := $DE; vPayload[1] := $AD; vPayload[2] := $BE; vPayload[3] := $EF;
  oTURN.CreatePermission('203.0.113.25');
  oTURN.SendIndication('203.0.113.25', 49200, vPayload);
end;
```

### SendChannelData

Sends a datagram to a peer using a bound channel, producing a smaller ChannelData message.

```pascal
procedure SendChannelData(const aChannelID: Word; const aData: string);
procedure SendChannelData(const aChannelID: Word; const aData: TBytes);
```

```cpp
void __fastcall SendChannelData(const unsigned short aChannelID, const UnicodeString aData);
void __fastcall SendChannelData(const unsigned short aChannelID, const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannelID` | `const Word` | Channel number previously assigned by a successful ChannelBind (range `0x4000`-`0x7FFF`). |
| `aData` | `const string` | Text payload to relay; converted to UTF-8 bytes before being framed as ChannelData. |

**Remarks**

Sends a ChannelData message (RFC 5766 section 11.5). The 4-byte ChannelData header (2 bytes channel + 2 bytes length) is much smaller than the 36+ byte SEND Indication header, which makes channels the preferred option for high-rate media such as RTP or DTLS.

Binary-payload variant of ChannelData. Use this overload for media packets or any content where a text encoding round-trip would corrupt the data. The payload is padded to a 4-byte boundary on the wire as required by RFC 5766.

**Example**

```pascal
oTURN.ChannelBind('203.0.113.25', 49200);
// Once OnTURNChannelBind fires with the assigned channel id:
oTURN.SendChannelData($4000, 'hello');
```

```pascal
var
  vRTP: TBytes;
begin
  // vRTP holds a serialized RTP packet.
  oTURN.SendChannelData($4000, vRTP);
end;
```

### ChannelBind

Binds a 16-bit channel number (0x4000-0x7FFF) to a peer for low-overhead ChannelData exchange.

```pascal
procedure ChannelBind(const aPeerIP: string; aPeerPort: Word);
```

```cpp
void __fastcall ChannelBind(const UnicodeString aPeerIP, unsigned short aPeerPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `const string` | IP address of the peer to bind the channel to. |
| `aPeerPort` | `Word` | UDP port of the peer to bind the channel to. |

**Remarks**

Sends a ChannelBind request (RFC 5766 section 11). The TURN server allocates a fresh channel number in the reserved range `0x4000`-`0x7FFF` and associates it with the peer transport address, also installing an implicit permission. Subsequent traffic can then use the compact ChannelData framing (4-byte header) via SendChannelData instead of the heavier SEND Indication (36+ byte header).

Channel bindings last 10 minutes and must be refreshed to stay alive; when `TURNOptions.AutoRefresh.Channels` is enabled the component reissues ChannelBind automatically. On success the event OnTURNChannelBind fires with the assigned channel number.

**Example**

```pascal
oTURN.ChannelBind('203.0.113.25', 49200);
```

### CreatePermission

Installs a 5-minute permission that allows a specific peer IP to reach the relayed transport address.

```pascal
procedure CreatePermission(const aPeerIP: string);
```

```cpp
void __fastcall CreatePermission(const UnicodeString aPeerIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPeerIP` | `const string` | IP address of the peer that is allowed to send traffic to the relayed transport address. If a permission already exists for this IP the server refreshes it. |

**Remarks**

Sends a CreatePermission request (RFC 5766 section 9). Permissions are bound to a peer IP address only (port is ignored) and expire 300 seconds after installation unless refreshed. Datagrams arriving on the relay from a peer without an active permission or bound channel are silently dropped by the TURN server.

On success the event OnTURNCreatePermission fires. When `TURNOptions.AutoRefresh.Permissions` is enabled the component reinstalls permissions automatically before they expire.

**Example**

```pascal
oTURN.CreatePermission('203.0.113.25');
```

### Clear

Resets the client state, releasing cached allocation, permissions and channel bindings.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

**Remarks**

Empties the internal caches that track the current allocation (relayed IP/port, lifetime, nonce), the active permissions and the channel bindings, and stops the AutoRefresh timer. The method does not send DEALLOCATE to the server; call `Refresh(0)` first if you want the relay released cleanly.

Use Clear after a connection-level error or when reconfiguring the component against a different TURN server to ensure a fresh authentication handshake on the next Allocate.

**Example**

```pascal
oTURN.Refresh(0);
oTURN.Clear;
oTURN.Host := 'turn2.sgcwebsockets.com';
oTURN.Allocate;
```

### SendRequest

Inherited generic STUN request used to send a Binding Request over the TURN transport.

```pascal
function SendRequest: Boolean;
```

```cpp
bool __fastcall SendRequest();
```

**Returns:** True when the request was successfully handed off to the transport for sending; False if the socket could not be opened. (`Boolean`)

**Remarks**

Inherited from TsgcSTUNClient. Sends a plain STUN Binding Request (RFC 5389) to the configured Host using the same socket that carries TURN traffic. This is useful when the TURN server also doubles as a STUN server (common with coturn) and the application wants to discover its reflexive transport address without opening a second connection.

The response surfaces through the standard OnSTUNResponseSuccess or OnSTUNResponseError events.

**Example**

```pascal
if oTURN.SendRequest then
  DoLog('STUN Binding Request sent on TURN transport');
```

### WriteData

Writes raw bytes directly on the underlying TURN transport; used for custom payloads and diagnostics.

```pascal
procedure WriteData(const aBytes: TBytes);
procedure WriteData(const aIPAddress: string; aPort: Word; const aBytes: TBytes);
```

```cpp
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aBytes` | `const TBytes` | Bytes to write verbatim on the transport to the configured Host/Port. |
| `aIPAddress` | `const string` | Destination IP address; useful when the UDP socket talks to multiple endpoints. |
| `aPort` | `Word` | Destination UDP port. |

**Remarks**

Low-level escape hatch that writes the byte array directly on the socket connected to the TURN server without any STUN/TURN framing. Intended for diagnostics, custom attribute experiments and for replaying captured traces. Typical applications should use SendIndication or SendChannelData instead.

Variant that targets an explicit destination instead of the configured Host/Port. Used internally when the allocation needs to address a different server (for example after a 300 Try Alternate redirect) and exposed here for advanced scenarios such as hairpinning tests.

**Example**

```pascal
var
  vRaw: TBytes;
begin
  vRaw := TEncoding.UTF8.GetBytes('diagnostic');
  oTURN.WriteData(vRaw);
end;
```

```pascal
oTURN.WriteData('198.51.100.10', 3478, vRaw);
```


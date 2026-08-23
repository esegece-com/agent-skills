# TsgcTURNClient

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: string` | `string` | `__property UnicodeString Host;` | IP address or DNS name of the TURN server to which the client sends Allocate and related requests. |
| `Port: Integer` | `Integer` | `__property int Port;` | Listening port of the TURN server; defaults to 3478 as defined by RFC 5766. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` | Address family used to resolve the TURN server; defaults to IPv4. |
| `RetransmissionOptions: TsgcSTUNPRetransmissionClient_Options` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | `__property TsgcSTUNPRetransmissionClient_Options * RetransmissionOptions;` | UDP retransmission settings (RTO and MaxRetries) used to resend TURN requests when no response arrives. |
| `STUNOptions: TsgcSTUNClient_Options` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | `__property TsgcSTUNClient_Options * STUNOptions;` | Inherited STUN options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `Transport: TsgcStunTransport` | [TsgcStunTransport](../types/TsgcSTUNTransport.md) | `__property TsgcStunTransport * Transport;` | Transport used to connect to the TURN server: UDP, TCP or TLS. Default is UDP. |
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
procedure SendChannelData(const aChannelID: Word; const aData: string);
procedure ChannelBind(const aPeerIP: string; aPeerPort: Word);
procedure CreatePermission(const aPeerIP: string);
procedure Clear;
function SendRequest: Boolean;
function SendBindingRequest(const aHost: string; aPort: Integer): Boolean;
function GetLocalSocketBinding(var aIPAddress: string; var aPort: Word) : Boolean;
procedure WriteData(const aBytes: TBytes);
```

C++Builder

```cpp
void __fastcall Allocate();
void __fastcall Refresh(unsigned int aLifetime);
void __fastcall SendIndication(const UnicodeString aPeerIP, unsigned short aPeerPort, const UnicodeString aData);
void __fastcall SendChannelData(const unsigned short aChannelID, const UnicodeString aData);
void __fastcall ChannelBind(const UnicodeString aPeerIP, unsigned short aPeerPort);
void __fastcall CreatePermission(const UnicodeString aPeerIP);
void __fastcall Clear();
bool __fastcall SendRequest();
bool __fastcall SendBindingRequest(const UnicodeString aHost, int aPort);
bool __fastcall GetLocalSocketBinding(UnicodeString &aIPAddress, unsigned short &aPort);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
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


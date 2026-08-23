# TsgcSTUNClient

unit: sgcP2P
Edition: Standard

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: string` | `string` | `__property UnicodeString Host;` | IP address or DNS name of the STUN server to which the client sends Binding Requests. |
| `Port: Integer` | `Integer` | `__property int Port;` | Listening port of the STUN server; defaults to 3478 as defined by RFC 5389. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` | Address family used to resolve the STUN server; defaults to IPv4. |
| `RetransmissionOptions: TsgcSTUNPRetransmissionClient_Options` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | `__property TsgcSTUNPRetransmissionClient_Options * RetransmissionOptions;` | UDP retransmission settings (RTO and MaxRetries) used to resend Binding Requests when no response arrives. |
| `STUNOptions: TsgcSTUNClient_Options` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | `__property TsgcSTUNClient_Options * STUNOptions;` | STUN-specific options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `Transport: TsgcStunTransport` | [TsgcStunTransport](../types/TsgcSTUNTransport.md) | `__property TsgcStunTransport * Transport;` | Transport used to connect to the STUN server: UDP, TCP or TLS. Default is UDP. |
| `LogFile: TsgcSTUNLogFile` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | `__property TsgcSTUNLogFile * LogFile;` | Saves every STUN message sent or received to a file for debugging. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Selects how threaded events are synchronized with the main VCL/FMX thread. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only build version of the sgcWebSockets component library. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSTUNException: TsgcSTUNExceptionEvent` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | `__property TsgcSTUNExceptionEvent OnSTUNException;` | Fires when an unhandled exception is raised while processing STUN protocol messages. |
| `OnSTUNResponseError: TsgcSTUNResponseErrorEvent` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) | `__property TsgcSTUNResponseErrorEvent OnSTUNResponseError;` | Fires when the STUN server returns an error response; exposes the numeric Code and human-readable Reason. |
| `OnSTUNResponseSuccess: TsgcSTUNResponseSuccessEvent` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) | `__property TsgcSTUNResponseSuccessEvent OnSTUNResponseSuccess;` | Fires when the STUN server returns a successful Binding Response with the client mapped address. |
| `OnSTUNBeforeSend: TsgcSTUNBeforeSendEvent` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) | `__property TsgcSTUNBeforeSendEvent OnSTUNBeforeSend;` | Fires just before a STUN message is sent to the server, allowing last-minute inspection or modification of the outgoing message. |
| `OnSTUNUnknownMessage: TsgcSTUNUnknownMessageEvent` | [TsgcSTUNUnknownMessageEvent](../types/TsgcSTUNUnknownMessageEvent.md) | `__property TsgcSTUNUnknownMessageEvent OnSTUNUnknownMessage;` |  |
| `OnDTLSRead: TsgcSTUNDTLSReadEvent` | [TsgcSTUNDTLSReadEvent](../types/TsgcSTUNDTLSReadEvent.md) | `__property TsgcSTUNDTLSReadEvent OnDTLSRead;` |  |

## Methods

Delphi

```pascal
procedure Clear;
function SendRequest: Boolean;
function SendBindingRequest(const aHost: string; aPort: Integer): Boolean;
function GetLocalSocketBinding(var aIPAddress: string; var aPort: Word) : Boolean;
procedure WriteData(const aBytes: TBytes);
```

C++Builder

```cpp
void __fastcall Clear();
bool __fastcall SendRequest();
bool __fastcall SendBindingRequest(const UnicodeString aHost, int aPort);
bool __fastcall GetLocalSocketBinding(UnicodeString &aIPAddress, unsigned short &aPort);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
```

| Methods | Description |
| --- | --- |
| `Clear` | Clears the client internal state, cancelling any in-flight STUN transactions and freeing buffered messages. |
| `SendRequest` | Sends a STUN Binding Request to the configured server and returns True if the request was dispatched. |
| `WriteData` | Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair. |


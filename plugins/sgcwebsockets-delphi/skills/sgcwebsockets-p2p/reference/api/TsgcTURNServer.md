# TsgcTURNServer

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the TURN server; set to True to begin accepting ALLOCATE, Binding and relay requests. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Local IP address or host name the TURN server binds to when Active is set to True. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the TURN server listens on; defaults to 3478 as reserved by RFC 5766. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` | Address family used by the listening socket; defaults to IPv4. |
| `STUNOptions: TsgcSTUNServer_Options` | [TsgcSTUNServer_Options](../types/TsgcSTUNServer_Options.md) | `__property TsgcSTUNServer_Options * STUNOptions;` | STUN-level options inherited from TsgcSTUNServer: FINGERPRINT, SOFTWARE, Authentication and Binding-Response attributes. |
| `LogFile: TsgcSTUNLogFile` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | `__property TsgcSTUNLogFile * LogFile;` | Appends every STUN/TURN message received or sent by the server to a file for debugging. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Selects how threaded server events are synchronized with the main VCL/FMX thread. |
| `TURNOptions: TsgcTURNServer_Options` | [TsgcTURNServer_Options](../types/TsgcTURNServer_Options.md) | `__property TsgcTURNServer_Options * TURNOptions;` | TURN-specific options: default Allocation lifetime, port range, Relay IP and long-term credentials. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only build version of the sgcWebSockets component library. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSTUNException: TsgcSTUNExceptionEvent` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | `__property TsgcSTUNExceptionEvent OnSTUNException;` | Raised when an unhandled exception is caught while parsing or responding to a STUN/TURN message. |
| `OnSTUNRequestError: TsgcSTUNRequestErrorEvent` | [TsgcSTUNRequestErrorEvent](../types/TsgcSTUNRequestErrorEvent.md) | `__property TsgcSTUNRequestErrorEvent OnSTUNRequestError;` | Raised before the server sends a STUN/TURN error response; allows the handler to inspect or suppress the reply. |
| `OnSTUNRequestSuccess: TsgcSTUNRequestSuccessEvent` | [TsgcSTUNRequestSuccessEvent](../types/TsgcSTUNRequestSuccessEvent.md) | `__property TsgcSTUNRequestSuccessEvent OnSTUNRequestSuccess;` | Raised before the server sends a successful STUN/TURN response so the handler can inspect or veto the reply. |
| `OnSTUNRequestAuthorization: TsgcSTUNRequestAuthorizationEvent` | [TsgcSTUNRequestAuthorizationEvent](../types/TsgcSTUNRequestAuthorizationEvent.md) | `__property TsgcSTUNRequestAuthorizationEvent OnSTUNRequestAuthorization;` | Raised when an authenticated request arrives; supply the password associated with the incoming Username/Realm. |
| `OnTURNBeforeAllocate: TsgcTURNBeforeAllocateEvent` | [TsgcTURNBeforeAllocateEvent](../types/TsgcTURNBeforeAllocateEvent.md) | `__property TsgcTURNBeforeAllocateEvent OnTURNBeforeAllocate;` | Raised before a new Allocation is created; inspect the relayed IP/port and set Reject to refuse the ALLOCATE request. |
| `OnTURNBeforeRelayIndication: TsgcTURNBeforeRelayIndicationEvent` | [TsgcTURNBeforeRelayIndicationEvent](../types/TsgcTURNBeforeRelayIndicationEvent.md) | `__property TsgcTURNBeforeRelayIndicationEvent OnTURNBeforeRelayIndication;` | Raised before the server relays a Send-Indication payload to a peer; set Accept to False to drop the packet. |
| `OnTURNBeforeRelayChannelData: TsgcTURNBeforeRelayChannelDataEvent` | [TsgcTURNBeforeRelayChannelDataEvent](../types/TsgcTURNBeforeRelayChannelDataEvent.md) | `__property TsgcTURNBeforeRelayChannelDataEvent OnTURNBeforeRelayChannelData;` | Raised before the server relays a ChannelData payload to a peer; set Accept to False to drop the packet. |
| `OnTURNChannelDataDiscarded: TsgcTURNChannelDataDiscardedEvent` | [TsgcTURNChannelDataDiscardedEvent](../types/TsgcTURNChannelDataDiscardedEvent.md) | `__property TsgcTURNChannelDataDiscardedEvent OnTURNChannelDataDiscarded;` | Raised when a ChannelData message is dropped because the channel number is invalid or has no permission. |
| `OnTURNMessageDiscarded: TsgcTURNMessageDiscardedEvent` | [TsgcTURNMessageDiscardedEvent](../types/TsgcTURNMessageDiscardedEvent.md) | `__property TsgcTURNMessageDiscardedEvent OnTURNMessageDiscarded;` | Raised when a TURN message received by the server is discarded before any response is produced. |
| `OnTURNCreateAllocation: TsgcTURNAllocationEvent` | [TsgcTURNAllocationEvent](../types/TsgcTURNAllocationEvent.md) | `__property TsgcTURNAllocationEvent OnTURNCreateAllocation;` | Raised after a new Allocation has been successfully created for a client. |
| `OnTURNDeleteAllocation: TsgcTURNAllocationEvent` | [TsgcTURNAllocationEvent](../types/TsgcTURNAllocationEvent.md) | `__property TsgcTURNAllocationEvent OnTURNDeleteAllocation;` | Raised after an Allocation has been removed, either by client refresh-to-zero or because its lifetime expired. |

## Methods

Delphi

```pascal
function AddBinding(const aIPAddress: string; aPort: Integer) : TIdSocketHandle;
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
```

C++Builder

```cpp
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort);
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
```

| Methods | Description |
| --- | --- |
| `AddBinding` | Adds an extra listening endpoint (IP/port) to the TURN server without stopping the bindings already in place. |
| `RemoveBinding` | Removes a previously added listening endpoint and closes its socket without stopping the TURN server. |


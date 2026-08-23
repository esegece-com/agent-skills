# TsgcSTUNServer

unit: sgcP2P
Edition: Professional

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the STUN server; set to True to begin listening for Binding Requests. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Local IP address or host name the STUN server binds to when Active is set to True. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the STUN server listens on; defaults to 3478 as reserved by RFC 5389. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion * IPVersion;` | Address family used by the listening socket; defaults to IPv4. |
| `STUNOptions: TsgcSTUNServer_Options` | [TsgcSTUNServer_Options](../types/TsgcSTUNServer_Options.md) | `__property TsgcSTUNServer_Options * STUNOptions;` | Server-side STUN options: FINGERPRINT, SOFTWARE, Authentication and the attributes added to Binding Responses. |
| `LogFile: TsgcSTUNLogFile` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | `__property TsgcSTUNLogFile * LogFile;` | Appends every STUN message received or sent by the server to a file for debugging. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Selects how threaded server events are synchronized with the main VCL/FMX thread. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only build version of the sgcWebSockets component library. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSTUNException: TsgcSTUNExceptionEvent` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | `__property TsgcSTUNExceptionEvent OnSTUNException;` | Raised when an unhandled exception is caught while parsing or responding to a STUN message. |
| `OnSTUNRequestError: TsgcSTUNRequestErrorEvent` | [TsgcSTUNRequestErrorEvent](../types/TsgcSTUNRequestErrorEvent.md) | `__property TsgcSTUNRequestErrorEvent OnSTUNRequestError;` | Raised before the server sends a STUN error response; allows the handler to inspect or suppress the reply. |
| `OnSTUNRequestSuccess: TsgcSTUNRequestSuccessEvent` | [TsgcSTUNRequestSuccessEvent](../types/TsgcSTUNRequestSuccessEvent.md) | `__property TsgcSTUNRequestSuccessEvent OnSTUNRequestSuccess;` | Raised before the server sends a successful Binding Response so the handler can inspect or veto the reply. |
| `OnSTUNRequestAuthorization: TsgcSTUNRequestAuthorizationEvent` | [TsgcSTUNRequestAuthorizationEvent](../types/TsgcSTUNRequestAuthorizationEvent.md) | `__property TsgcSTUNRequestAuthorizationEvent OnSTUNRequestAuthorization;` | Raised when a Binding Request requires authentication; supply the password associated with the incoming Username/Realm. |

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
| `AddBinding` | Adds an extra listening endpoint (IP/port) to the STUN server without restarting the currently active bindings. |
| `RemoveBinding` | Removes a previously added listening endpoint and closes its socket without stopping the STUN server. |


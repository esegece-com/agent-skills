# TsgcSTUNServer

unit: sgcP2P
Edition: Professional

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The STUN server can be configured with or without Authentication, can verify Fingerprint Attribute, send an alternate server and more.

**TsgcSTUNServer** is the server that implements the STUN protocol and allows you to process binding requests from STUN clients.

The STUN server can be configured with or without Authentication, can verify Fingerprint Attribute, send an alternate server and more.

### Basic usage

Usually STUN servers run on UDP port 3478 and don't require authentication, so in order to configure a STUN server, set the listening port (by default 3478) and start the server.

Configure the server

- Port: the listening Server port, example: 3478

Set the property **Active = True** to start the STUN server.

```pascal
    oSTUN := TsgcSTUNServer.Create(nil);
    oSTUN.Port := 3478;
    oSTUN.Active := True;
```

```cpp
    TsgcSTUNServer oSTUN = new TsgcSTUNServer();
    oSTUN->Port = 3478;
    oSTUN->Active = true;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the STUN server; set to True to begin listening for Binding Requests. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Local IP address or host name the STUN server binds to when Active is set to True. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the STUN server listens on; defaults to 3478 as reserved by RFC 5389. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family used by the listening socket; defaults to IPv4. |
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
function AddBinding(const aIPAddress: string; aPort: Integer): TIdSocketHandle;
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

## Method details

### AddBinding

Adds an extra listening endpoint (IP/port) to the STUN server without restarting the currently active bindings.

```pascal
function AddBinding(const aIPAddress: string; aPort: Integer): TIdSocketHandle;
```

```cpp
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Local IPv4/IPv6 address to bind to. Use an empty string, `0.0.0.0` or `::` to listen on every interface. |
| `aPort` | `Integer` | Local UDP port (1 to 65535) on which the STUN server accepts Binding Requests. Use `3478` to match the IANA-reserved STUN port. |

**Returns:** The newly created TIdSocketHandle, or the existing one when an entry for the same IP/port is already present. The handle is owned by the internal Bindings collection and must not be freed by the caller. (`TIdSocketHandle`)

**Remarks**

AddBinding adds a listening endpoint to the server while Active is True, without stopping any binding already in place. Use it to expose the STUN service on several interfaces (for example IPv4 and IPv6 on the same host), or to enable the OTHER-ADDRESS attribute that requires the server to be reachable on a second address/port. When the supplied IP/port is already bound the existing handle is returned and no additional socket is opened. The OTHER-ADDRESS / RESPONSE-ORIGIN attributes produced in successful Binding Responses are derived from the set of active bindings.

**Example**

```pascal
oSTUN.AddBinding('0.0.0.0', 3478);
oSTUN.AddBinding('::', 3478);
oSTUN.Active := True;
```

### RemoveBinding

Removes a previously added listening endpoint and closes its socket without stopping the STUN server.

```pascal
function RemoveBinding(const aIPAddress: string; aPort: Integer): Boolean;
```

```cpp
bool __fastcall RemoveBinding(const UnicodeString aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Local IP address of the binding to remove. Must match the value previously passed to AddBinding (or the Host of the default binding). |
| `aPort` | `Integer` | Local UDP port of the binding to remove. |

**Returns:** True when a matching endpoint was found and removed; False when no binding with the supplied IP/port exists. (`Boolean`)

**Remarks**

RemoveBinding is the runtime counterpart of AddBinding: it stops the listener thread attached to the matching endpoint, closes its UDP socket and removes the entry from the internal Bindings collection, while the remaining endpoints keep serving STUN requests unchanged. It is typically used to drop a redundant interface, rotate the listening port without calling ReStart, or tear down a secondary address once it is no longer needed. When no entry matches the supplied IP/port the server is left untouched and the method returns False.

**Example**

```pascal
if not oSTUN.RemoveBinding('0.0.0.0', 3478) then
  ShowMessage('STUN binding not found');
```


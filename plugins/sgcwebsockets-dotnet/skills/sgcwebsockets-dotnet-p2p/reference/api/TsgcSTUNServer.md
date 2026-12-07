# TsgcSTUNServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The STUN server can be configured with or without Authentication, can verify Fingerprint Attribute, send an alternate server and more.

**TsgcSTUNServer** is the server that implements the STUN protocol and allows you to process binding requests from STUN clients.

The STUN server can be configured with or without Authentication, can verify Fingerprint Attribute, send an alternate server and more.

### Basic usage

Usually STUN servers run on UDP port 3478 and don't require authentication, so in order to configure a STUN server, set the listening port (by default 3478) and start the server.

Configure the server

- Port: the listening Server port, example: 3478

Set the property **Active = True** to start the STUN server.

```csharp
    TsgcSTUNServer oSTUN = new TsgcSTUNServer();
    oSTUN.Port = 3478;
    oSTUN.Active = true;
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts or stops the STUN server; set to True to begin listening for Binding Requests. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | |
| `string Host { get; set; }` | `string` | Local IP address or host name the STUN server binds to when Active is set to True. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Address family used by the listening socket; defaults to IPv4. |
| `string LastError { get; }` | `string` | |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | Appends every STUN message received or sent by the server to a file for debugging. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Selects how threaded server events are synchronized with the main VCL/FMX thread. |
| `int Port { get; set; }` | `int` | UDP port the STUN server listens on; defaults to 3478 as reserved by RFC 5389. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcSTUNServer_Options STUNOptions { get; set; }` | [TsgcSTUNServer_Options](../types/TsgcSTUNServer_Options.md) | Server-side STUN options: FINGERPRINT, SOFTWARE, Authentication and the attributes added to Binding Responses. |
| `string Version { get; }` | `string` | Read-only build version of the sgcWebSockets component library. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | Raised when an unhandled exception is caught while parsing or responding to a STUN message. |
| `OnSTUNRequestAuthorization` | [TsgcSTUNRequestAuthorizationEvent](../types/TsgcSTUNRequestAuthorizationEvent.md) | Raised when a Binding Request requires authentication; supply the password associated with the incoming Username/Realm. |
| `OnSTUNRequestError` | [TsgcSTUNRequestErrorEvent](../types/TsgcSTUNRequestErrorEvent.md) | Raised before the server sends a STUN error response; allows the handler to inspect or suppress the reply. |
| `OnSTUNRequestSuccess` | [TsgcSTUNRequestSuccessEvent](../types/TsgcSTUNRequestSuccessEvent.md) | Raised before the server sends a successful Binding Response so the handler can inspect or veto the reply. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBinding(string aIPAddress, int aPort)` | `void` | Adds an extra listening endpoint (IP/port) to the STUN server without restarting the currently active bindings. |
| `void Dispose()` | `void` | |
| `void QueueClear()` | `void` | |
| `bool RemoveBinding(string aIPAddress, int aPort)` | `bool` | Removes a previously added listening endpoint and closes its socket without stopping the STUN server. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### AddBinding

Adds an extra listening endpoint (IP/port) to the STUN server without restarting the currently active bindings.

```csharp
void AddBinding(string aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IPv4/IPv6 address to bind to. Use an empty string, `0.0.0.0` or `::` to listen on every interface. |
| `aPort` | `int` | Local UDP port (1 to 65535) on which the STUN server accepts Binding Requests. Use `3478` to match the IANA-reserved STUN port. |

**Remarks**

AddBinding adds a listening endpoint to the server while Active is True, without stopping any binding already in place. Use it to expose the STUN service on several interfaces (for example IPv4 and IPv6 on the same host), or to enable the OTHER-ADDRESS attribute that requires the server to be reachable on a second address/port. When the supplied IP/port is already bound the existing handle is returned and no additional socket is opened. The OTHER-ADDRESS / RESPONSE-ORIGIN attributes produced in successful Binding Responses are derived from the set of active bindings.

### RemoveBinding

Removes a previously added listening endpoint and closes its socket without stopping the STUN server.

```csharp
bool RemoveBinding(string aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IP address of the binding to remove. Must match the value previously passed to AddBinding (or the Host of the default binding). |
| `aPort` | `int` | Local UDP port of the binding to remove. |

**Returns:** True when a matching endpoint was found and removed; False when no binding with the supplied IP/port exists. (`bool`)

**Remarks**

RemoveBinding is the runtime counterpart of AddBinding: it stops the listener thread attached to the matching endpoint, closes its UDP socket and removes the entry from the internal Bindings collection, while the remaining endpoints keep serving STUN requests unchanged. It is typically used to drop a redundant interface, rotate the listening port without calling ReStart, or tear down a secondary address once it is no longer needed. When no entry matches the supplied IP/port the server is left untouched and the method returns False.


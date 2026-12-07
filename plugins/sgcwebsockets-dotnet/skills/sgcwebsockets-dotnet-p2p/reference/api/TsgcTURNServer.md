# TsgcTURNServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TURN Server supports Long-Term Authentication, Allocation, Permissions, Channel Data and more.

**TsgcTURNServer** is the server that implements the TURN protocol and allows you to process requests from TURN clients. The component inherits from TsgcSTUNServer, so all methods and properties are available on TsgcTURNServer.

TURN Server supports Long-Term Authentication, Allocation, Permissions, Channel Data and more.

### Basic usage

Usually TURN servers run on UDP port 3478 and require Long-Term credentials, so in order to configure a TURN server, set the listening port (by default 3478) and start the server.

Configure the server

- Port: the listening Server port, example: 3478
- Define the Long-Term Credentials properties in TURNOptions.Authentication.LongTermCredentials
- Handle the OnSTUNRequestAuthorization to set the password when a TURN client sends a request to TURN Server.

Set the property **Active = True** to start the TURN server.

```csharp
    TsgcTURNServer oTURN = new TsgcTURNServer();
    oTURN.Port = 3478;
    oTURN.TURNOptions.Authentication.Enabled = true;
    oTURN.TURNOptions.Authentication.LongTermCredentials.Enabled = true;
    oTURN.TURNOptions.Authentication.LongTermCredentials.Realm = "esegece.com";
    oTURN.Active = true;
    void OnSTUNRequestAuthorization(TObject Sender, const TsgcSTUN_Message aRequest,
      const string aUsername, const string aRealm, ref string Password)
    {
      if ((aUsername == "user") && (aRealm == "esegece.com"))
      {
        Password = "password";
      }
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts or stops the TURN server; set to True to begin accepting ALLOCATE, Binding and relay requests. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | |
| `string Host { get; set; }` | `string` | Local IP address or host name the TURN server binds to when Active is set to True. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Address family used by the listening socket; defaults to IPv4. |
| `string LastError { get; }` | `string` | |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | Appends every STUN/TURN message received or sent by the server to a file for debugging. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Selects how threaded server events are synchronized with the main VCL/FMX thread. |
| `int Port { get; set; }` | `int` | UDP port the TURN server listens on; defaults to 3478 as reserved by RFC 5766. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcSTUNServer_Options STUNOptions { get; set; }` | [TsgcSTUNServer_Options](../types/TsgcSTUNServer_Options.md) | STUN-level options inherited from TsgcSTUNServer: FINGERPRINT, SOFTWARE, Authentication and Binding-Response attributes. |
| `TsgcTURNServer_Options TURNOptions { get; set; }` | [TsgcTURNServer_Options](../types/TsgcTURNServer_Options.md) | TURN-specific options: default Allocation lifetime, port range, Relay IP and long-term credentials. |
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
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | Raised when an unhandled exception is caught while parsing or responding to a STUN/TURN message. |
| `OnSTUNRequestAuthorization` | [TsgcSTUNRequestAuthorizationEvent](../types/TsgcSTUNRequestAuthorizationEvent.md) | Raised when an authenticated request arrives; supply the password associated with the incoming Username/Realm. |
| `OnSTUNRequestError` | [TsgcSTUNRequestErrorEvent](../types/TsgcSTUNRequestErrorEvent.md) | Raised before the server sends a STUN/TURN error response; allows the handler to inspect or suppress the reply. |
| `OnSTUNRequestSuccess` | [TsgcSTUNRequestSuccessEvent](../types/TsgcSTUNRequestSuccessEvent.md) | Raised before the server sends a successful STUN/TURN response so the handler can inspect or veto the reply. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddBinding(string aIPAddress, int aPort)` | `void` | Adds an extra listening endpoint (IP/port) to the TURN server without stopping the bindings already in place. |
| `void Dispose()` | `void` | |
| `void QueueClear()` | `void` | |
| `bool RemoveBinding(string aIPAddress, int aPort)` | `bool` | Removes a previously added listening endpoint and closes its socket without stopping the TURN server. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

## Method details

### AddBinding

Adds an extra listening endpoint (IP/port) to the TURN server without stopping the bindings already in place.

```csharp
void AddBinding(string aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IPv4/IPv6 address to bind to. Use an empty string, `0.0.0.0` or `::` to listen on every interface. |
| `aPort` | `int` | Local UDP port (1 to 65535) on which the TURN server accepts client requests. Use `3478` to match the IANA-reserved TURN port. |

**Remarks**

AddBinding adds a listening endpoint to the server while Active is True, without stopping any binding already in place. Use it to expose the TURN service on several interfaces (for example IPv4 and IPv6 on the same host) or to accept clients on an alternate port. Each additional endpoint receives the full TURN method set (ALLOCATE, REFRESH, CREATE-PERMISSION, CHANNEL-BIND, Send/Data indications and ChannelData) plus plain STUN Binding Requests. When the supplied IP/port is already bound the existing handle is returned and no additional socket is opened. The relay ports assigned to individual Allocations are not affected by this call — they are drawn from the TURNOptions.Allocation.MinPort–MaxPort range.

### RemoveBinding

Removes a previously added listening endpoint and closes its socket without stopping the TURN server.

```csharp
bool RemoveBinding(string aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `string` | Local IP address of the binding to remove. Must match the value previously passed to AddBinding (or the Host of the default binding). |
| `aPort` | `int` | Local UDP port of the binding to remove. |

**Returns:** True when a matching endpoint was found and removed; False when no binding with the supplied IP/port exists. (`bool`)

**Remarks**

RemoveBinding is the runtime counterpart of AddBinding: it stops the listener attached to the matching endpoint, closes its UDP socket and removes the entry from the internal Bindings collection while the remaining endpoints keep serving TURN requests unchanged. Existing Allocations owned by clients that were reached through the removed endpoint stay alive on their relay sockets until they expire or the client issues a REFRESH with `lifetime = 0`; only the listener for new requests on that IP/port is torn down. When no entry matches the supplied IP/port the server is left untouched and the method returns False.


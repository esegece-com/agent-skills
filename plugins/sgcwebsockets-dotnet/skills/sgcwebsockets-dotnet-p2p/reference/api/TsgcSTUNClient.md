# TsgcSTUNClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcSTUNClient component.

**TsgcSTUNClient** is the client that implements the STUN protocol and allows you to send binding requests to STUN servers.

The component allows you to use **UDP** and **TCP** as transport. When using UDP as transport, it implements a **Retransmission mechanism** to re-send requests if the response has not arrived after a short time.

### Basic usage

Usually STUN servers run on UDP port 3478 and don't require authentication, so in order to send a STUN request binding, fill the server properties to allow the client to know where to connect and Handle the events where the component will receive the response from server.

Configure the server

- Host: the IP or DNS name of the server, example: stun.sgcwebsockets.com
- Port: the listening Server port, example: 3478

Call the method **SendRequest**, to send a request binding to STUN server.

Handle the events

- If the server returns a successful response, the event **OnSTUNResponseSuccess** will be called and you can access the binding information by reading the **aBinding** object.
- If the server returns an error, the event **OnSTUNResponseError** will be called and you can access the Error Code and Reason reading the **aError** object.

```csharp
    TsgcSTUNClient oSTUN = new TsgcSTUNClient();
    oSTUN.Host = "stun.sgcwebsockets.com";
    oSTUN.Port = 3478;
    oSTUN.SendRequest();

    private void OnSTUNResponseSuccess(Component Sender, TsgcSocketConnection aSocket,
      TsgcSTUN_Message aMessage, TsgcSTUN_ResponseBinding aBinding)
    {
      DoLog("Remote IP: " + aBinding.RemoteIP + ". Remote Port: " + IntToStr(aBinding.RemotePort));
    }

    private void OnSTUNResponseError(Component Sender, TsgcSocketConnection aSocket,
      TsgcSTUN_Message aMessage, TsgcSTUN_ResponseError aError)
    {
      DoLog("Error: " + Int32.Parse(aError.Code) + " " + aError.Reason);
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Host { get; set; }` | `string` | IP address or DNS name of the STUN server to which the client sends Binding Requests. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Address family used to resolve the STUN server; defaults to IPv4. |
| `string LastError { get; }` | `string` | |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) | Saves every STUN message sent or received to a file for debugging. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Selects how threaded events are synchronized with the main VCL/FMX thread. |
| `int Port { get; set; }` | `int` | Listening port of the STUN server; defaults to 3478 as defined by RFC 5389. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcSTUNPRetransmissionClient_Options RetransmissionOptions { get; set; }` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | UDP retransmission settings (RTO and MaxRetries) used to resend Binding Requests when no response arrives. |
| `TsgcSTUNClient_Options STUNOptions { get; set; }` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | STUN-specific options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `TsgcSTUNTransport Transport { get; set; }` | [TsgcSTUNTransport](../types/TsgcSTUNTransport.md) | Transport used to connect to the STUN server: UDP, TCP or TLS. Default is UDP. |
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
| `OnSTUNBeforeSend` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) | Fires just before a STUN message is sent to the server, allowing last-minute inspection or modification of the outgoing message. |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) | Fires when an unhandled exception is raised while processing STUN protocol messages. |
| `OnSTUNResponseError` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) | Fires when the STUN server returns an error response; exposes the numeric Code and human-readable Reason. |
| `OnSTUNResponseSuccess` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) | Fires when the STUN server returns a successful Binding Response with the client mapped address. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Clear()` | `void` | Clears the client internal state, cancelling any in-flight STUN transactions and freeing buffered messages. |
| `void Close()` | `void` | |
| `void Dispose()` | `void` | |
| `bool GetLocalSocketBinding(out string aIPAddress, out int aPort)` | `bool` | |
| `void QueueClear()` | `void` | |
| `bool SendBindingRequest(string aHost, int aPort)` | `bool` | |
| `bool SendRequest()` | `bool` | Sends a STUN Binding Request to the configured server and returns True if the request was dispatched. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void WriteData(byte[] aBytes)` | `void` | Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair. |
| `void WriteData(string aIPAddress, int aPort, byte[] aBytes)` | `void` | Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair. |

## Method details

### Clear

Clears the client internal state, cancelling any in-flight STUN transactions and freeing buffered messages.

```csharp
void Clear();
```

**Remarks**

Resets the pending-transaction list and any cached retransmission timers. Call Clear before reconfiguring the client for a new server or after an error to make sure no stale state remains from a previous SendRequest.

### SendRequest

Sends a STUN Binding Request to the configured server and returns True if the request was dispatched.

```csharp
bool SendRequest();
```

**Returns:** Returns `True` when the Binding Request was queued for sending; `False` if the transport could not be opened or the request could not be serialized. (`bool`)

**Remarks**

Builds a STUN Binding Request (RFC 5389), optionally adding FINGERPRINT, SOFTWARE and MESSAGE-INTEGRITY attributes according to STUNOptions, and sends it to the endpoint defined by Host, Port, Transport and IPVersion. When UDP is used and RetransmissionOptions is enabled, the request is retransmitted until a response arrives or MaxRetries is reached. Responses are delivered through OnSTUNResponseSuccess or OnSTUNResponseError.

### WriteData

Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair.

```csharp
void WriteData(byte[] aBytes);
void WriteData(string aIPAddress, int aPort, byte[] aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aBytes` | `byte[]` | Raw bytes to send; normally a pre-built STUN message. |
| `aIPAddress` | `string` | Destination IP address (IPv4 or IPv6, matching IPVersion). |
| `aPort` | `int` | Destination UDP/TCP port. |

**Remarks**

Sends `aBytes` as-is to the currently configured STUN server (see Host/Port). Use this overload to transmit a custom STUN or TURN message that you have assembled manually.

Sends `aBytes` to an arbitrary host:port pair instead of the one defined by Host/Port. Typically used in STUN check scenarios where the server replies from a different address (RFC 5780 NAT Behavior Discovery) or when reusing the same socket to reach several STUN peers.


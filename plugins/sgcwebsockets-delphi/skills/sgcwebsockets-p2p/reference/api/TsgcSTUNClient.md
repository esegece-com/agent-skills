# TsgcSTUNClient

unit: sgcP2P
Edition: Standard

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    oSTUN := TsgcSTUNClient.Create(nil);
    oSTUN.Host := 'stun.sgcwebsockets.com';
    oSTUN.Port := 3478;
    oSTUN.SendRequest;

    procedure OnSTUNResponseSuccess(Sender: TObject; const aSocket: TsgcSocketConnection;
      const aMessage: TsgcSTUN_Message; const aBinding: TsgcSTUN_ResponseBinding);
    begin
      DoLog('Remote IP: ' + aBinding.RemoteIP + '. Remote Port: ' + IntToStr(aBinding.RemotePort));
    end;

    procedure OnSTUNResponseError(Sender: TObject; const aSocket: TsgcSocketConnection;
      const aMessage: TsgcSTUN_Message; const aError: TsgcSTUN_ResponseError);
    begin
      DoLog('Error: ' + IntToStr(aError.Code) + ' ' + aError.Reason);
    end;
```

```cpp
    TsgcSTUNClient oSTUN = new TsgcSTUNClient(this);
    oSTUN->Host = "stun.sgcwebsockets.com";
    oSTUN->Port = 3478;
    oSTUN->SendRequest();

    private void OnSTUNResponseSuccess(TObject *Sender, const TsgcSocketConnection *aSocket,
      const TsgcSTUN_Message *aMessage, const TsgcSTUN_ResponseBinding *aBinding)
    {
      DoLog("Remote IP: " + aBinding->RemoteIP + ". Remote Port: " + IntToStr(aBinding->RemotePort));
    }

    private void OnSTUNResponseError(TObject *Sender, const TsgcSocketConnection *aSocket,
      const TsgcSTUN_Message *aMessage, const TsgcSTUN_ResponseError *aError)
    {
      DoLog("Error: " + IntToStr(aError->Code) + " " + aError->Reason);
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: string` | `string` | `__property UnicodeString Host;` | IP address or DNS name of the STUN server to which the client sends Binding Requests. |
| `Port: Integer` | `Integer` | `__property int Port;` | Listening port of the STUN server; defaults to 3478 as defined by RFC 5389. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family used to resolve the STUN server; defaults to IPv4. |
| `RetransmissionOptions: TsgcSTUNPRetransmissionClient_Options` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) | `__property TsgcSTUNPRetransmissionClient_Options * RetransmissionOptions;` | UDP retransmission settings (RTO and MaxRetries) used to resend Binding Requests when no response arrives. |
| `STUNOptions: TsgcSTUNClient_Options` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) | `__property TsgcSTUNClient_Options * STUNOptions;` | STUN-specific options: FINGERPRINT, SOFTWARE attribute and Authentication credentials. |
| `Transport: TsgcStunTransport` | [TsgcStunTransport](../types/TsgcSTUNTransport.md) | `__property TsgcStunTransport Transport;` | Transport used to connect to the STUN server: UDP, TCP or TLS. Default is UDP. |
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
function GetLocalSocketBinding(var aIPAddress: string; var aPort: Word): Boolean;
procedure WriteData(const aBytes: TBytes);
procedure WriteData(const aIPAddress: string; aPort: Word; const aBytes: TBytes);
```

C++Builder

```cpp
void __fastcall Clear();
bool __fastcall SendRequest();
bool __fastcall SendBindingRequest(const UnicodeString aHost, int aPort);
bool __fastcall GetLocalSocketBinding(UnicodeString &aIPAddress, unsigned short &aPort);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
void __fastcall WriteData(const UnicodeString aIPAddress, unsigned short aPort, const System::DynamicArray<System::Byte> aBytes);
```

| Methods | Description |
| --- | --- |
| `Clear` | Clears the client internal state, cancelling any in-flight STUN transactions and freeing buffered messages. |
| `SendRequest` | Sends a STUN Binding Request to the configured server and returns True if the request was dispatched. |
| `WriteData` | Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair. |

## Method details

### Clear

Clears the client internal state, cancelling any in-flight STUN transactions and freeing buffered messages.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

**Remarks**

Resets the pending-transaction list and any cached retransmission timers. Call Clear before reconfiguring the client for a new server or after an error to make sure no stale state remains from a previous SendRequest.

**Example**

```pascal
oSTUN.Clear;
oSTUN.Host := 'stun2.sgcwebsockets.com';
oSTUN.SendRequest;
```

### SendRequest

Sends a STUN Binding Request to the configured server and returns True if the request was dispatched.

```pascal
function SendRequest: Boolean;
```

```cpp
bool __fastcall SendRequest();
```

**Returns:** Returns `True` when the Binding Request was queued for sending; `False` if the transport could not be opened or the request could not be serialized. (`Boolean`)

**Remarks**

Builds a STUN Binding Request (RFC 5389), optionally adding FINGERPRINT, SOFTWARE and MESSAGE-INTEGRITY attributes according to STUNOptions, and sends it to the endpoint defined by Host, Port, Transport and IPVersion. When UDP is used and RetransmissionOptions is enabled, the request is retransmitted until a response arrives or MaxRetries is reached. Responses are delivered through OnSTUNResponseSuccess or OnSTUNResponseError.

**Example**

```pascal
oSTUN := TsgcSTUNClient.Create(nil);
oSTUN.Host := 'stun.sgcwebsockets.com';
oSTUN.Port := 3478;
if oSTUN.SendRequest then
  DoLog('STUN Binding Request sent');
```

### WriteData

Advanced: sends raw bytes over the STUN client socket, either to the connected peer or to an explicit IP/port pair.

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
| `aBytes` | `const TBytes` | Raw bytes to send; normally a pre-built STUN message. |
| `aIPAddress` | `const string` | Destination IP address (IPv4 or IPv6, matching IPVersion). |
| `aPort` | `Word` | Destination UDP/TCP port. |

**Remarks**

Sends `aBytes` as-is to the currently configured STUN server (see Host/Port). Use this overload to transmit a custom STUN or TURN message that you have assembled manually.

Sends `aBytes` to an arbitrary host:port pair instead of the one defined by Host/Port. Typically used in STUN check scenarios where the server replies from a different address (RFC 5780 NAT Behavior Discovery) or when reusing the same socket to reach several STUN peers.

**Example**

```pascal
var
  vBytes: TBytes;
begin
  vBytes := BuildCustomStunMessage;
  oSTUN.WriteData(vBytes);
end;
```

```pascal
var
  vBytes: TBytes;
begin
  vBytes := BuildCustomStunMessage;
  oSTUN.WriteData('192.0.2.10', 3478, vBytes);
end;
```


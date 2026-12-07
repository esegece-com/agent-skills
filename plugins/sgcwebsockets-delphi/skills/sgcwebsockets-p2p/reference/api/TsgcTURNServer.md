# TsgcTURNServer

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    oTURN := TsgcTURNServer.Create(nil);
    oTURN.Port := 3478;
    oTURN.TURNOptions.Authentication.Enabled := True;
    oTURN.TURNOptions.Authentication.LongTermCredentials.Enabled := True;
    oTURN.TURNOptions.Authentication.LongTermCredentials.Realm := 'esegece.com';
    oTURN.Active := True;
    procedure OnSTUNRequestAuthorization(Sender: TObject; const aRequest: TsgcSTUN_Message;
      const aUsername, aRealm: string; var Password: string);
    begin
      if (aUsername = 'user') and (aRealm = 'esegece.com') then
        Password := 'password';
    end;
```

```cpp
    TsgcTURNServer oTURN = new TsgcTURNServer();
    oTURN->Port = 3478;
    oTURN->TURNOptions->Authentication->Enabled = true;
    oTURN->TURNOptions->Authentication->LongTermCredentials->Enabled = true;
    oTURN->TURNOptions->Authentication->LongTermCredentials->Realm = "esegece.com";
    oTURN->Active = true;
    void OnSTUNRequestAuthorization(TObject *Sender, const TsgcSTUN_Message *aRequest,
      const string aUsername, const string aRealm, ref string Password)
    {
      if ((aUsername == "user") && (aRealm == "esegece.com"))
      {
        Password = "password";
      }
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the TURN server; set to True to begin accepting ALLOCATE, Binding and relay requests. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Local IP address or host name the TURN server binds to when Active is set to True. |
| `Port: Integer` | `Integer` | `__property int Port;` | UDP port the TURN server listens on; defaults to 3478 as reserved by RFC 5766. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Address family used by the listening socket; defaults to IPv4. |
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
| `AddBinding` | Adds an extra listening endpoint (IP/port) to the TURN server without stopping the bindings already in place. |
| `RemoveBinding` | Removes a previously added listening endpoint and closes its socket without stopping the TURN server. |

## Method details

### AddBinding

Adds an extra listening endpoint (IP/port) to the TURN server without stopping the bindings already in place.

```pascal
function AddBinding(const aIPAddress: string; aPort: Integer): TIdSocketHandle;
```

```cpp
TIdSocketHandle * __fastcall AddBinding(const UnicodeString aIPAddress, int aPort);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIPAddress` | `const string` | Local IPv4/IPv6 address to bind to. Use an empty string, `0.0.0.0` or `::` to listen on every interface. |
| `aPort` | `Integer` | Local UDP port (1 to 65535) on which the TURN server accepts client requests. Use `3478` to match the IANA-reserved TURN port. |

**Returns:** The newly created TIdSocketHandle, or the existing one when an entry for the same IP/port is already present. The handle is owned by the internal Bindings collection and must not be freed by the caller. (`TIdSocketHandle`)

**Remarks**

AddBinding adds a listening endpoint to the server while Active is True, without stopping any binding already in place. Use it to expose the TURN service on several interfaces (for example IPv4 and IPv6 on the same host) or to accept clients on an alternate port. Each additional endpoint receives the full TURN method set (ALLOCATE, REFRESH, CREATE-PERMISSION, CHANNEL-BIND, Send/Data indications and ChannelData) plus plain STUN Binding Requests. When the supplied IP/port is already bound the existing handle is returned and no additional socket is opened. The relay ports assigned to individual Allocations are not affected by this call — they are drawn from the TURNOptions.Allocation.MinPort–MaxPort range.

**Example**

```pascal
oTURN.AddBinding('0.0.0.0', 3478);
oTURN.AddBinding('::', 3478);
oTURN.Active := True;
```

### RemoveBinding

Removes a previously added listening endpoint and closes its socket without stopping the TURN server.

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

RemoveBinding is the runtime counterpart of AddBinding: it stops the listener attached to the matching endpoint, closes its UDP socket and removes the entry from the internal Bindings collection while the remaining endpoints keep serving TURN requests unchanged. Existing Allocations owned by clients that were reached through the removed endpoint stay alive on their relay sockets until they expire or the client issues a REFRESH with `lifetime = 0`; only the listener for new requests on that IP/port is torn down. When no entry matches the supplied IP/port the server is left untouched and the method returns False.

**Example**

```pascal
if not oTURN.RemoveBinding('0.0.0.0', 3478) then
  ShowMessage('TURN binding not found');
```


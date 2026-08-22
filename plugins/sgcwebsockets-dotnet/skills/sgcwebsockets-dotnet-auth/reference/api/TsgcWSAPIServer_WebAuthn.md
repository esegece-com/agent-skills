# TsgcWSAPIServer_WebAuthn

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSServerAPIWebAuthn_Endpoints_Options EndpointsOptions { get; set; }` | [TsgcWSServerAPIWebAuthn_Endpoints_Options](../types/TsgcWSServerAPIWebAuthn_Endpoints_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
| `string Version { get; }` | `string` |
| `TsgcWSServerAPIWebAuthn_Options WebAuthnOptions { get; set; }` | [TsgcWSServerAPIWebAuthn_Options](../types/TsgcWSServerAPIWebAuthn_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddCredential(string aJSON)` | `void` |
| `string GetAuthenticationOptionsResponse(string aPayload)` | `string` |
| `string GetRegistrationOptionsResponse(string aPayload)` | `string` |
| `void ValidateAuthenticationOptions(string aPayload)` | `void` |
| `void ValidateRegistrationOptions(string aPayload)` | `void` |


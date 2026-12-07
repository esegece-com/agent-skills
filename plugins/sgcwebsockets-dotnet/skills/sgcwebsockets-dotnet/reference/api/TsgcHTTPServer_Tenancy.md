# TsgcHTTPServer_Tenancy

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_REST_Server_Tenancy

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ClaimName { get; set; }` | `string` |
| `string DefaultTenant { get; set; }` | `string` |
| `string HeaderName { get; set; }` | `string` |
| `string HostSuffix { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int PathSegmentIndex { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTPTenantResolution Resolution { get; set; }` | [TsgcHTTPTenantResolution](../types/TsgcHTTPTenantResolution.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnResolveTenant` | [TsgcHTTPTenantOnResolveTenant](../types/TsgcHTTPTenantOnResolveTenant.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool Enabled()` | `bool` |
| `void QueueClear()` | `void` |
| `string ResolveTenant(string aHost, string aPath, string aHeaderValue, string aJWTPayload)` | `string` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |


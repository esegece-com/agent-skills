# TsgcMailOAuth2

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_Mail_OAuth2

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AccessToken { get; }` | `string` |
| `string ClientId { get; set; }` | `string` |
| `string ClientSecret { get; set; }` | `string` |
| `string CustomAuthURL { get; set; }` | `string` |
| `string CustomDeviceAuthorizationURL { get; set; }` | `string` |
| `string CustomScope { get; set; }` | `string` |
| `string CustomTokenURL { get; set; }` | `string` |
| `DateTime ExpiresAt { get; }` | `DateTime` |
| `TsgcMailOAuth2Flow Flow { get; set; }` | [TsgcMailOAuth2Flow](../types/TsgcMailOAuth2Flow.md) |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) |
| `string LastError { get; }` | `string` |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcMailOAuth2Protocols Protocols { get; set; }` | [TsgcMailOAuth2Protocols](../types/TsgcMailOAuth2Protocols.md) |
| `TsgcMailOAuth2Provider Provider { get; set; }` | [TsgcMailOAuth2Provider](../types/TsgcMailOAuth2Provider.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `string RefreshToken { get; set; }` | `string` |
| `string TenantId { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDeviceCode` | [TsgcMailOAuth2DeviceCodeEvent](../types/TsgcMailOAuth2DeviceCodeEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcMailOAuth2ErrorEvent](../types/TsgcMailOAuth2ErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnTokensChanged` | [TsgcMailOAuth2TokensEvent](../types/TsgcMailOAuth2TokensEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `string GetAuthURL()` | `string` |
| `string GetDeviceAuthorizationURL()` | `string` |
| `string GetOAuthBearer(string aUser, string aHost, int aPort)` | `string` |
| `string GetOAuthBearerRaw(string aUser, string aHost, int aPort)` | `string` |
| `string GetScope()` | `string` |
| `string GetTokenURL()` | `string` |
| `string GetXOAuth2(string aUser)` | `string` |
| `string GetXOAuth2Raw(string aUser)` | `string` |
| `void QueueClear()` | `void` |
| `bool Refresh()` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |


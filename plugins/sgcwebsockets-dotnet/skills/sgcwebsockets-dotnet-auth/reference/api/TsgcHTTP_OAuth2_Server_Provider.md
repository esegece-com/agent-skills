# TsgcHTTP_OAuth2_Server_Provider

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPOAuthApps Apps { get; set; }` | [TsgcHTTPOAuthApps](../types/TsgcHTTPOAuthApps.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTPOAuth2ServerProvider_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2ServerProvider_Options](../types/TsgcHTTPOAuth2ServerProvider_Options.md) |
| `TsgcHTTPOAuthProviders Providers { get; set; }` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) |
| `bool QueueMessages { get; set; }` | `bool` |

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
| `OnOAuth2BeforeRequest` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) |
| `OnOAuth2IsPrivateEndpoint` | [TsgcHTTPOAuth2IsPrivateEndpointEvent](../types/TsgcHTTPOAuth2IsPrivateEndpointEvent.md) |
| `OnOAuth2ProviderTokenUnknown` | [TsgcHTTPOAuth2ProviderTokenUnknownEvent](../types/TsgcHTTPOAuth2ProviderTokenUnknownEvent.md) |
| `OnOAuth2ProviderTokenValid` | [TsgcHTTPOAuth2ProviderTokenValidEvent](../types/TsgcHTTPOAuth2ProviderTokenValidEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcHTTPOAuth2ProviderToken AddToken(TsgcHTTPOAuthProvider aProvider, string aToken, string aScope, DateTime aExpires, string aRefreshToken)` | [TsgcHTTPOAuth2ProviderToken](../types/TsgcHTTPOAuth2ProviderToken.md) |
| `void ClearProviders()` | `void` |
| `string Delete(string aToken, string aURL, List<string> aHeaders, string aBody)` | `string` |
| `string Delete(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `string Get(string aToken, string aURL, List<string> aHeaders)` | `string` |
| `string Get(TsgcHTTPRequest aRequest, string aURL, List<string> aHeaders)` | `string` |
| `TsgcHTTPOAuthApp GetApp(string aName)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuthApp GetAppByClientId(string aClientId)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuthProvider GetProviderByCallbackRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) |
| `TsgcHTTPOAuthProvider GetProviderByLoginRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` |
| `bool IsPrivateEndpoint(string aEndpoint)` | `bool` |
| `string Patch(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Patch(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Put(string aToken, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Put(TsgcHTTPRequest aRequest, string aURL, string aBody, List<string> aHeaders)` | `string` |
| `void QueueClear()` | `void` |
| `bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret)` | `bool` |
| `bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL)` | `bool` |
| `bool RemoveToken(string aID)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool UnRegisterApp(string aName)` | `bool` |
| `bool UnRegisterProvider(string aName)` | `bool` |


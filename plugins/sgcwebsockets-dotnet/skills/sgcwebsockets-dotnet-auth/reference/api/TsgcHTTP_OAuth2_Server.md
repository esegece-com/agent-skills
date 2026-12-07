# TsgcHTTP_OAuth2_Server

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
| `TsgcHTTPOAuth2Server_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2Server_Options](../types/TsgcHTTPOAuth2Server_Options.md) |
| `TsgcHTTPOAuthProviders Providers { get; set; }` | [TsgcHTTPOAuthProviders](../types/TsgcHTTPOAuthProviders.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTPServer_Users Users { get; set; }` | [TsgcHTTPServer_Users](../types/TsgcHTTPServer_Users.md) |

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
| `OnOAuth2AfterAccessToken` | [TsgcHTTPOAuth2AfterAccessTokenEvent](../types/TsgcHTTPOAuth2AfterAccessTokenEvent.md) |
| `OnOAuth2AfterIntrospectToken` | [TsgcHTTPOAuth2AfterIntrospectTokenEvent](../types/TsgcHTTPOAuth2AfterIntrospectTokenEvent.md) |
| `OnOAuth2AfterRefreshToken` | [TsgcHTTPOAuth2AfterRefreshTokenEvent](../types/TsgcHTTPOAuth2AfterRefreshTokenEvent.md) |
| `OnOAuth2AfterRevokeToken` | [TsgcHTTPOAuth2AfterRevokeTokenEvent](../types/TsgcHTTPOAuth2AfterRevokeTokenEvent.md) |
| `OnOAuth2AfterValidateAccessToken` | [TsgcHTTPOAuth2AfterValidateAccessTokenEvent](../types/TsgcHTTPOAuth2AfterValidateAccessTokenEvent.md) |
| `OnOAuth2Authentication` | [TsgcHTTPOAuth2AuthenticationEvent](../types/TsgcHTTPOAuth2AuthenticationEvent.md) |
| `OnOAuth2BeforeDispatchPage` | [TsgcHTTPOAuth2BeforeDispatchPageEvent](../types/TsgcHTTPOAuth2BeforeDispatchPageEvent.md) |
| `OnOAuth2BeforeRequest` | [TsgcHTTPOAuth2BeforeRequestEvent](../types/TsgcHTTPOAuth2BeforeRequestEvent.md) |
| `OnOAuth2DeviceAuthorization` | [TsgcHTTPOAuth2DeviceAuthorizationEvent](../types/TsgcHTTPOAuth2DeviceAuthorizationEvent.md) |
| `OnOAuth2DeviceCodeVerification` | [TsgcHTTPOAuth2DeviceCodeVerificationEvent](../types/TsgcHTTPOAuth2DeviceCodeVerificationEvent.md) |
| `OnOAuth2ResponseError` | [TsgcHTTPOAuth2ResponseErrorEvent](../types/TsgcHTTPOAuth2ResponseErrorEvent.md) |
| `OnOAuth2Unauthorized` | [TsgcHTTPOAuth2UnauthorizedEvent](../types/TsgcHTTPOAuth2UnauthorizedEvent.md) |
| `OnOAuth2ValidateDPoP` | [TsgcHTTPOAuth2ValidateDPoPEvent](../types/TsgcHTTPOAuth2ValidateDPoPEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AddToken(string aAppName, string aToken, DateTime aExpires, string aRefreshToken, string aScope)` | `bool` |
| `void ClearProviders()` | `void` |
| `void Dispose()` | `void` |
| `bool DoProcessHTTP(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `TsgcHTTPOAuth2Request ExchangeAuthorizationCode(string aCode, string aCodeVerifier, TsgcWSConnection aConnection)` | [TsgcHTTPOAuth2Request](../types/TsgcHTTPOAuth2Request.md) |
| `TsgcHTTPOAuthApp GetApp(string aName)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuthApp GetAppByClientId(string aClientId)` | [TsgcHTTPOAuthApp](../types/TsgcHTTPOAuthApp.md) |
| `void GetOAuth2ResponseError(TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders)` | `void` |
| `TsgcHTTPOAuthProvider GetProviderByCallbackRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) |
| `TsgcHTTPOAuthProvider GetProviderByLoginRequest(List<string> aHeaders)` | [TsgcHTTPOAuthProvider](../types/TsgcHTTPOAuthProvider.md) |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, List<string> aHeaders)` | `bool` |
| `bool IsOAuth2TokenValid(TsgcWSConnection aConnection, string aToken)` | `bool` |
| `bool IsOAuth2Unauthorized(TsgcWSConnection aConnection)` | `bool` |
| `TsgcHTTPOAuth2Request IssueAuthorizationCode(string aClientId, string aRedirectURI, string aScope, string aState, TsgcOAuth2GrantTypes aGrantType, string aCodeChallenge, string aCodeChallengeMethod)` | [TsgcHTTPOAuth2Request](../types/TsgcHTTPOAuth2Request.md) |
| `void QueueClear()` | `void` |
| `bool RegisterApp(string aName, string aRedirectURI, out string clientId, out string clientSecret)` | `bool` |
| `bool RegisterProvider(string aName, string aClientId, string aClientSecret, string aAuthorizeURL, string aTokenURL, string aScope, string aURL, string aCallbackURL)` | `bool` |
| `bool RemoveToken(string aToken)` | `bool` |
| `bool RemoveTokenByRefreshToken(string aRefreshToken)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool UnRegisterApp(string aName)` | `bool` |
| `bool UnRegisterProvider(string aName)` | `bool` |


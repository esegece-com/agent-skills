# TsgcHTTP_OIDC_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_OIDC_Client

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AccessToken { get; }` | `string` |
| `TsgcHTTPOAuth_AuthorizationServer AuthorizationServerOptions { get; set; }` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) |
| `int CurrentExpiresIn { get; }` | `int` |
| `string CurrentRefreshToken { get; }` | `string` |
| `string CurrentToken { get; }` | `string` |
| `string CurrentTokenData { get; }` | `string` |
| `string CurrentTokenType { get; }` | `string` |
| `string DPoPNonce { get; }` | `string` |
| `TsgcHTTPOAuth2_DPoP_Options DPoPOptions { get; set; }` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) |
| `string DiscoveryDocument { get; }` | `string` |
| `string EndSessionEndpoint { get; }` | `string` |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) |
| `string IDToken { get; }` | `string` |
| `string IDTokenClaims { get; }` | `string` |
| `bool IDTokenValid { get; }` | `bool` |
| `string IdentityAssertion { get; }` | `string` |
| `TsgcHTTPOAuth2_IdentityAssertion_Options IdentityAssertionOptions { get; set; }` | [TsgcHTTPOAuth2_IdentityAssertion_Options](../types/TsgcHTTPOAuth2_IdentityAssertion_Options.md) |
| `TsgcOIDCJWKS JWKS { get; }` | [TsgcOIDCJWKS](../types/TsgcOIDCJWKS.md) |
| `string JWKSURI { get; }` | `string` |
| `string LastError { get; }` | `string` |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) |
| `string Nonce { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTPOAuth2_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) |
| `TsgcOIDC_Options OIDCOptions { get; set; }` | [TsgcOIDC_Options](../types/TsgcOIDC_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `string TokenType { get; }` | `string` |
| `string UserInfoEndpoint { get; }` | `string` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterAccessToken` | [TsgcOnAuth2AfterAccessToken](../types/TsgcOnAuth2AfterAccessToken.md) |
| `OnAfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCode](../types/TsgcOnAuth2AfterAuthorizeCode.md) |
| `OnAfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectToken](../types/TsgcOnAuth2AfterIntrospectToken.md) |
| `OnAfterRefreshToken` | [TsgcOnAuth2AfterRefreshToken](../types/TsgcOnAuth2AfterRefreshToken.md) |
| `OnAfterRevokeToken` | [TsgcOnAuth2AfterRevokeToken](../types/TsgcOnAuth2AfterRevokeToken.md) |
| `OnAfterTokenExchange` | [TsgcOnAuth2AfterTokenExchange](../types/TsgcOnAuth2AfterTokenExchange.md) |
| `OnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) |
| `OnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) |
| `OnBeforeAccessToken` | [TsgcOnAuth2BeforeAccessToken](../types/TsgcOnAuth2BeforeAccessToken.md) |
| `OnBeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCode](../types/TsgcOnAuth2BeforeAuthorizeCode.md) |
| `OnBeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectToken](../types/TsgcOnAuth2BeforeIntrospectToken.md) |
| `OnBeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshToken](../types/TsgcOnAuth2BeforeRefreshToken.md) |
| `OnBeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeToken](../types/TsgcOnAuth2BeforeRevokeToken.md) |
| `OnBeforeTokenExchange` | [TsgcOnAuth2BeforeTokenExchange](../types/TsgcOnAuth2BeforeTokenExchange.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDPoPSign` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) |
| `OnDeviceCode` | [TsgcOnAuth2DeviceCode](../types/TsgcOnAuth2DeviceCode.md) |
| `OnDeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpired](../types/TsgcOnAuth2DeviceCodeExpired.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnErrorAccessToken` | [TsgcOnAuth2ErrorAccessToken](../types/TsgcOnAuth2ErrorAccessToken.md) |
| `OnErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCode](../types/TsgcOnAuth2ErrorAuthorizeCode.md) |
| `OnErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectToken](../types/TsgcOnAuth2ErrorIntrospectToken.md) |
| `OnErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshToken](../types/TsgcOnAuth2ErrorRefreshToken.md) |
| `OnErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeToken](../types/TsgcOnAuth2ErrorRevokeToken.md) |
| `OnErrorTokenExchange` | [TsgcOnAuth2ErrorTokenExchange](../types/TsgcOnAuth2ErrorTokenExchange.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPResponse` | [TsgcOnAuth2HTTPResponse](../types/TsgcOnAuth2HTTPResponse.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnOIDCIDToken` | [TsgcOIDCIDTokenEvent](../types/TsgcOIDCIDTokenEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Discover()` | `void` |
| `void Dispose()` | `void` |
| `void ExchangeAuthorizationCode(string aCode)` | `void` |
| `void GenerateDPoPKeyPair()` | `void` |
| `string GetAuthorizationURL()` | `string` |
| `string GetDPoPJWKThumbprint()` | `string` |
| `string GetDPoPProof(string aMethod, string aURL, string aAccessToken)` | `string` |
| `string GetUserInfo(string aAccessToken)` | `string` |
| `void Introspect(string aToken, string aTokenTypeHint)` | `void` |
| `string PublicKeyToJWK(string aPEM)` | `string` |
| `void QueueClear()` | `void` |
| `void Refresh(string aRefreshToken)` | `void` |
| `void Revoke(string aToken, string aTokenTypeHint)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `bool ValidateIDToken(string aIDToken, out string aClaims, out string aError, string aNonce)` | `bool` |


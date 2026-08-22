# TsgcHTTP_OAuth2_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPOAuth_AuthorizationServer AuthorizationServerOptions { get; set; }` | [TsgcHTTPOAuth_AuthorizationServer](../types/TsgcHTTPOAuth_AuthorizationServer.md) |
| `TsgcHTTPOAuth2_DPoP_Options DPoPOptions { get; set; }` | [TsgcHTTPOAuth2_DPoP_Options](../types/TsgcHTTPOAuth2_DPoP_Options.md) |
| `TsgcHTTPClient_Options HTTPClientOptions { get; set; }` | [TsgcHTTPClient_Options](../types/TsgcHTTPClient_Options.md) |
| `string ID { get; set; }` | `string` |
| `TsgcHTTPOAuth_LocalServerOptions LocalServerOptions { get; set; }` | [TsgcHTTPOAuth_LocalServerOptions](../types/TsgcHTTPOAuth_LocalServerOptions.md) |
| `TsgcHTTPOAuth2_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2_Options](../types/TsgcHTTPOAuth2_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterAccessToken` | [TsgcOnAuth2AfterAccessTokenEvent](../types/TsgcOnAuth2AfterAccessTokenEvent.md) |
| `OnAfterAuthorizeCode` | [TsgcOnAuth2AfterAuthorizeCodeEvent](../types/TsgcOnAuth2AfterAuthorizeCodeEvent.md) |
| `OnAfterIntrospectToken` | [TsgcOnAuth2AfterIntrospectTokenEvent](../types/TsgcOnAuth2AfterIntrospectTokenEvent.md) |
| `OnAfterRefreshToken` | [TsgcOnAuth2AfterRefreshTokenEvent](../types/TsgcOnAuth2AfterRefreshTokenEvent.md) |
| `OnAfterRevokeToken` | [TsgcOnAuth2AfterRevokeTokenEvent](../types/TsgcOnAuth2AfterRevokeTokenEvent.md) |
| `OnBeforeAccessToken` | [TsgcOnAuth2BeforeAccessTokenEvent](../types/TsgcOnAuth2BeforeAccessTokenEvent.md) |
| `OnBeforeAuthorizeCode` | [TsgcOnAuth2BeforeAuthorizeCodeEvent](../types/TsgcOnAuth2BeforeAuthorizeCodeEvent.md) |
| `OnBeforeIntrospectToken` | [TsgcOnAuth2BeforeIntrospectTokenEvent](../types/TsgcOnAuth2BeforeIntrospectTokenEvent.md) |
| `OnBeforeRefreshToken` | [TsgcOnAuth2BeforeRefreshTokenEvent](../types/TsgcOnAuth2BeforeRefreshTokenEvent.md) |
| `OnBeforeRevokeToken` | [TsgcOnAuth2BeforeRevokeTokenEvent](../types/TsgcOnAuth2BeforeRevokeTokenEvent.md) |
| `OnDPoPSign` | [TsgcOnDPoPSignEvent](../types/TsgcOnDPoPSignEvent.md) |
| `OnDeviceCode` | [TsgcOnAuth2DeviceCodeEvent](../types/TsgcOnAuth2DeviceCodeEvent.md) |
| `OnDeviceCodeExpired` | [TsgcOnAuth2DeviceCodeExpiredEvent](../types/TsgcOnAuth2DeviceCodeExpiredEvent.md) |
| `OnErrorAccessToken` | [TsgcOnAuth2ErrorAccessTokenEvent](../types/TsgcOnAuth2ErrorAccessTokenEvent.md) |
| `OnErrorAuthorizeCode` | [TsgcOnAuth2ErrorAuthorizeCodeEvent](../types/TsgcOnAuth2ErrorAuthorizeCodeEvent.md) |
| `OnErrorIntrospectToken` | [TsgcOnAuth2ErrorIntrospectTokenEvent](../types/TsgcOnAuth2ErrorIntrospectTokenEvent.md) |
| `OnErrorRefreshToken` | [TsgcOnAuth2ErrorRefreshTokenEvent](../types/TsgcOnAuth2ErrorRefreshTokenEvent.md) |
| `OnErrorRevokeToken` | [TsgcOnAuth2ErrorRevokeTokenEvent](../types/TsgcOnAuth2ErrorRevokeTokenEvent.md) |
| `OnException` | [TsgcOnAuth2ExceptionEvent](../types/TsgcOnAuth2ExceptionEvent.md) |
| `OnHTTPResponse` | [TsgcOnAuth2HTTPResponseEvent](../types/TsgcOnAuth2HTTPResponseEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void GenerateDPoPKeyPair()` | `void` |
| `string GetDPoPJWKThumbprint()` | `string` |
| `string GetDPoPProof(string aMethod, string aURL, string aAccessToken)` | `string` |
| `void Introspect(string aToken, string aTokenTypeHint)` | `void` |
| `void Refresh(string aRefresh_Token)` | `void` |
| `void Revoke(string aToken, string aTokenTypeHint)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |


# TsgcHTTP_OAuth2_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `TsgcHTTPOAuth2Server_Options OAuth2Options { get; set; }` | [TsgcHTTPOAuth2Server_Options](../types/TsgcHTTPOAuth2Server_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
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
| `OnOAuth2Unauthorized` | [TsgcHTTPOAuth2UnauthorizedEvent](../types/TsgcHTTPOAuth2UnauthorizedEvent.md) |
| `OnOAuth2ValidateDPoP` | [TsgcHTTPOAuth2ValidateDPoPEvent](../types/TsgcHTTPOAuth2ValidateDPoPEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddApp(string aName, string aRedirectURI, string aClientId, string aClientSecret)` | `void` |
| `void AddToken(string aAppName, string aToken, long Expires, string aRefreshToken)` | `void` |
| `void RegisterApp(string aName, string aRedirectURI, string aClientId, string aClientSecret)` | `void` |
| `void RemoveToken(string aToken)` | `void` |
| `void RemoveTokenByRefreshToken(string aRefreshToken)` | `void` |
| `void UnRegisterApp(string aName)` | `void` |


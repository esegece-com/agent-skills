# TsgcHTTPOAuth2Request

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPOAuthApp App { get; set; }` | [TsgcHTTPOAuthApp](TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuth2Authentication Authentication { get; set; }` | [TsgcHTTPOAuth2Authentication](TsgcHTTPOAuth2Authentication.md) |
| `string AuthorizationCode { get; set; }` | `string` |
| `string Client_Id { get; set; }` | `string` |
| `TsgcOAuth2CurrentState CurrentState { get; set; }` | [TsgcOAuth2CurrentState](TsgcOAuth2CurrentState.md) |
| `string DPoP_JKT { get; set; }` | `string` |
| `TsgcOAuth2GrantTypes GrantType { get; set; }` | [TsgcOAuth2GrantTypes](TsgcOAuth2GrantTypes.md) |
| `string PKCE_CodeChallenge { get; set; }` | `string` |
| `string PKCE_CodeChallengeMethod { get; set; }` | `string` |
| `string PKCE_CodeVerifier { get; set; }` | `string` |
| `string Redirect_URI { get; set; }` | `string` |
| `string Response_Type { get; set; }` | `string` |
| `string Scope { get; set; }` | `string` |
| `string State { get; set; }` | `string` |
| `TsgcHTTPOAuth2AccessToken Token { get; set; }` | [TsgcHTTPOAuth2AccessToken](TsgcHTTPOAuth2AccessToken.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void NewToken()` | `void` |
| `void RefreshToken()` | `void` |


# TsgcHTTPOAuthApps

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcHTTPOAuthApp AddApp(string aName, string aRedirectURI, string aClientId, string aClientSecret, int aExpiresIn, bool aRefreshToken, TsgcOAuth2AllowedGrantTypes aAllowedGrantTypes)` | [TsgcHTTPOAuthApp](TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuthApp GetApp(string aName)` | [TsgcHTTPOAuthApp](TsgcHTTPOAuthApp.md) |
| `TsgcHTTPOAuthApp GetAppByClientId(string aClientId)` | [TsgcHTTPOAuthApp](TsgcHTTPOAuthApp.md) |
| `bool RemoveApp(string aName)` | `bool` |


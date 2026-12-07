# TsgcHTTP_JWTPayload

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string JSONText { get; }` | `string` |
| `string aud { get; set; }` | `string` |
| `long exp { get; set; }` | `long` |
| `long iat { get; set; }` | `long` |
| `string iss { get; set; }` | `string` |
| `string jti { get; set; }` | `string` |
| `long nbf { get; set; }` | `long` |
| `string sub { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddKeyValue(string aKey, string aValue)` | `void` |
| `void AddKeyValue(string aKey, bool aValue)` | `void` |
| `void ClearKeyValues()` | `void` |


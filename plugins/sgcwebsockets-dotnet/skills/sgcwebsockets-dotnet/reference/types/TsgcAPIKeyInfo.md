# TsgcAPIKeyInfo

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `DateTime ExpiresAt { get; set; }` | `DateTime` |
| `DateTime IssuedAt { get; set; }` | `DateTime` |
| `string Key { get; set; }` | `string` |
| `DateTime LastUsedAt { get; set; }` | `DateTime` |
| `string Owner { get; set; }` | `string` |
| `string Prefix { get; set; }` | `string` |
| `string[] Scopes { get; set; }` | `string[]` |
| `TsgcAPIKeyStatus Status { get; set; }` | [TsgcAPIKeyStatus](TsgcAPIKeyStatus.md) |
| `long UsageCount { get; set; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `bool Equals(TsgcAPIKeyInfo other)` | `bool` |
| `bool Equals(object obj)` | `bool` |
| `int GetHashCode()` | `int` |


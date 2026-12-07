# TsgcAPIKeyStats

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `long ActiveKeys { get; }` | `long` |
| `long ExpiredKeys { get; }` | `long` |
| `DateTime LastIssuedAt { get; }` | `DateTime` |
| `long RevokedKeys { get; }` | `long` |
| `long TotalKeys { get; }` | `long` |
| `long TotalValidationFailures { get; }` | `long` |
| `long TotalValidations { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `void DecrementActiveKeys()` | `void` |
| `void IncrementActiveKeys()` | `void` |
| `void IncrementExpiredKeys()` | `void` |
| `void IncrementRevokedKeys()` | `void` |
| `void IncrementTotalKeys()` | `void` |
| `void IncrementValidationFailures()` | `void` |
| `void IncrementValidations()` | `void` |
| `void Reset()` | `void` |
| `void SetLastIssuedAt(DateTime aValue)` | `void` |


# TsgcHTTPServerStats

kind: class
unit: sgcHTTP_REST_Server_Stats

## Properties

| Delphi | Type |
| --- | --- |
| `TotalRequests: Int64 (read-only)` | `Int64` |
| `Status1xx: Int64 (read-only)` | `Int64` |
| `Status2xx: Int64 (read-only)` | `Int64` |
| `Status3xx: Int64 (read-only)` | `Int64` |
| `Status4xx: Int64 (read-only)` | `Int64` |
| `Status5xx: Int64 (read-only)` | `Int64` |
| `LatencyMinMs: Cardinal (read-only)` | `Cardinal` |
| `LatencyAvgMs: Cardinal (read-only)` | `Cardinal` |
| `LatencyMaxMs: Cardinal (read-only)` | `Cardinal` |
| `ActiveConnections: Integer (read-only)` | `Integer` |
| `UptimeSeconds: Int64 (read-only)` | `Int64` |
| `Active: Boolean` | `Boolean` |
| `Endpoints: TsgcHTTPServerStatsEndpoints_Options` | [TsgcHTTPServerStatsEndpoints_Options](./TsgcHTTPServerStatsEndpoints_Options.md) |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](./TsgcWSFirewall.md) |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](./TsgcWSRateLimiter.md) |
| `CircuitBreaker: TsgcWSCircuitBreaker` | [TsgcWSCircuitBreaker](./TsgcWSCircuitBreaker.md) |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](./TsgcWSAPIKeyManager.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnStats: TsgcHTTPServerStatsEvent` | [TsgcHTTPServerStatsEvent](./TsgcHTTPServerStatsEvent.md) |

## Methods

```pascal
procedure RegisterRequest(const aPath: string; aStatusCode: Integer; aElapsedMs: Cardinal);
procedure SetActiveConnections(aValue: Integer);
procedure Reset;
function IsMetricsRequest(const aPath: string): Boolean;
function IsHealthRequest(const aPath: string): Boolean;
function GetMetricsText: string;
function GetHealthJSON: string;
procedure GetEndpointStats(aList: TStrings);
```


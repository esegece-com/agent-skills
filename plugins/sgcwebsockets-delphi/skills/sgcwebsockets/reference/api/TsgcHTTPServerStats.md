# TsgcHTTPServerStats

unit: sgcHTTP_REST_Server_Stats
Edition: Standard

Add `sgcHTTP_REST_Server_Stats` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `TotalRequests: Int64 (read-only)` | `Int64` | `__property long long TotalRequests /* read-only */;` |
| `Status1xx: Int64 (read-only)` | `Int64` | `__property long long Status1xx /* read-only */;` |
| `Status2xx: Int64 (read-only)` | `Int64` | `__property long long Status2xx /* read-only */;` |
| `Status3xx: Int64 (read-only)` | `Int64` | `__property long long Status3xx /* read-only */;` |
| `Status4xx: Int64 (read-only)` | `Int64` | `__property long long Status4xx /* read-only */;` |
| `Status5xx: Int64 (read-only)` | `Int64` | `__property long long Status5xx /* read-only */;` |
| `LatencyMinMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyMinMs /* read-only */;` |
| `LatencyAvgMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyAvgMs /* read-only */;` |
| `LatencyMaxMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyMaxMs /* read-only */;` |
| `ActiveConnections: Integer (read-only)` | `Integer` | `__property int ActiveConnections /* read-only */;` |
| `UptimeSeconds: Int64 (read-only)` | `Int64` | `__property long long UptimeSeconds /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Endpoints: TsgcHTTPServerStatsEndpoints_Options` | [TsgcHTTPServerStatsEndpoints_Options](../types/TsgcHTTPServerStatsEndpoints_Options.md) | `__property TsgcHTTPServerStatsEndpoints_Options * Endpoints;` |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` |
| `CircuitBreaker: TsgcWSCircuitBreaker` | [TsgcWSCircuitBreaker](../types/TsgcWSCircuitBreaker.md) | `__property TsgcWSCircuitBreaker * CircuitBreaker;` |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnStats: TsgcHTTPServerStatsEvent` | [TsgcHTTPServerStatsEvent](../types/TsgcHTTPServerStatsEvent.md) | `__property TsgcHTTPServerStatsEvent OnStats;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall RegisterRequest(const UnicodeString aPath, int aStatusCode, unsigned int aElapsedMs);
void __fastcall SetActiveConnections(int aValue);
void __fastcall Reset();
bool __fastcall IsMetricsRequest(const UnicodeString aPath);
bool __fastcall IsHealthRequest(const UnicodeString aPath);
UnicodeString __fastcall GetMetricsText();
UnicodeString __fastcall GetHealthJSON();
void __fastcall GetEndpointStats(TStrings * aList);
```


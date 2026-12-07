# TsgcHTTPServerStats

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_REST_Server_Stats

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` |
| `bool Active { get; set; }` | `bool` |
| `int ActiveConnections { get; }` | `int` |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | `TsgcWSCircuitBreaker` |
| `TsgcHTTPServerStatsEndpoints_Options Endpoints { get; }` | [TsgcHTTPServerStatsEndpoints_Options](../types/TsgcHTTPServerStatsEndpoints_Options.md) |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) |
| `string LastError { get; }` | `string` |
| `int LatencyAvgMs { get; }` | `int` |
| `int LatencyMaxMs { get; }` | `int` |
| `int LatencyMinMs { get; }` | `int` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` |
| `long Status1xx { get; }` | `long` |
| `long Status2xx { get; }` | `long` |
| `long Status3xx { get; }` | `long` |
| `long Status4xx { get; }` | `long` |
| `long Status5xx { get; }` | `long` |
| `long TotalRequests { get; }` | `long` |
| `long UptimeSeconds { get; }` | `long` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnStats` | [TsgcHTTPServerStatsEvent](../types/TsgcHTTPServerStatsEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void GetEndpointStats(List<string> aList)` | `void` |
| `string GetHealthJSON()` | `string` |
| `string GetMetricsText()` | `string` |
| `bool IsHealthRequest(string aPath)` | `bool` |
| `bool IsMetricsRequest(string aPath)` | `bool` |
| `void QueueClear()` | `void` |
| `void RegisterRequest(string aPath, int aStatusCode, int aElapsedMs)` | `void` |
| `void Reset()` | `void` |
| `void SetActiveConnections(int aValue)` | `void` |
| `void SetEndpoints(TsgcHTTPServerStatsEndpoints_Options aValue)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |


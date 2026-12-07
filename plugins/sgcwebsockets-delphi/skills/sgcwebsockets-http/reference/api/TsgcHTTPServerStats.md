# TsgcHTTPServerStats

unit: sgcHTTP_REST_Server_Stats
Edition: Professional

Add `sgcHTTP_REST_Server_Stats` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Statistics component for the REST server — counts requests, responses by status class, latency and connections, and publishes them on /metrics in Prometheus format and on /health as JSON.

TsgcHTTPServerStats is the single place to ask how a server is doing. It keeps one set of counters per component instance: total requests, responses grouped by status class (1xx, 2xx, 3xx, 4xx, 5xx), the minimum, mean and maximum request duration in milliseconds, the number of connections currently open, the seconds elapsed since the counters started, and one request counter per request document. Every counter is updated under a critical section, so the component is safe to read from any thread while the server is serving.

The component does not intercept anything by itself: it only counts and formats. You attach it to a server the same way the firewall or the rate limiter are attached, by assigning it to the **ServerStats** property of a TsgcHTTPRESTServer. From that moment the server feeds it with every request it serves and answers the two built-in endpoints on its behalf.

Both endpoints are **disabled by default** and must be enabled one by one: `Endpoints.Metrics.Enabled` and `Endpoints.Health.Enabled` are both False when the component is created, so a server that is upgraded never starts publishing statistics on its own. The paths default to `/metrics` and `/health` and can be changed to anything you prefer. Both endpoints are served after the server Authentication gate, so they inherit whatever authentication the server enforces (Basic, JWT, OAuth2, API key) and are never public unless the server itself is public.

The /metrics endpoint answers the Prometheus text exposition format version 0.0.4 with the content type `text/plain; version=0.0.4; charset=utf-8`, so a Prometheus server scrapes it directly with **no exporter, no sidecar and no bridge in between**. Point a scrape job at the endpoint and the series show up as they are.

Follow the steps below to configure this component:

**1.** Drop a TsgcHTTPServerStats component in the form, or create it by code.

**2.** Enable the endpoints you want to publish. Both are off by default and each one is enabled individually.

oStats.Endpoints.Metrics.Enabled := true; oStats.Endpoints.Health.Enabled := true;

**3.** Change the paths only if the defaults clash with your own routes. An empty Path disables the endpoint even when Enabled is true.

oStats.Endpoints.Metrics.Path := '/internal/metrics'; oStats.Endpoints.Health.Path := '/internal/health';

**4.** Assign the component to the ServerStats property of a TsgcHTTPRESTServer. That single line is the whole wiring.

oServer.ServerStats := oStats;

**5.** Optionally attach the other server components you already use. When a **RateLimiter**, a **Firewall**, an **APIKeyManager** or a **CircuitBreaker** is assigned, its own counters are appended to the metrics output as extra `sgc_ratelimiter_*`, `sgc_firewall_*`, `sgc_apikey_*` and `sgc_circuitbreaker_*` blocks. Those four properties are compiled only when the matching conditional (`SGC_RATELIMITER`, `SGC_FIREWALL`, `SGC_APIKEYMANAGER`, `SGC_CIRCUITBREAKER`) is defined, and the counters are read from the components, never duplicated here.

**6.** Set the server property Active = true and scrape the endpoint.

**/metrics output:** Prometheus text exposition format 0.0.4, LF line endings. The metric names below are always emitted; the per-endpoint block is added for every distinct request document that has been counted.

# HELP sgc_server_uptime_seconds Seconds since the counters started. # TYPE sgc_server_uptime_seconds gauge sgc_server_uptime_seconds 3600 # HELP sgc_server_active_connections Connections currently open on the server. # TYPE sgc_server_active_connections gauge sgc_server_active_connections 12 # HELP sgc_server_requests_total HTTP requests handled by the server. # TYPE sgc_server_requests_total counter sgc_server_requests_total 48219 # HELP sgc_server_responses_total HTTP responses by status class. # TYPE sgc_server_responses_total counter sgc_server_responses_total{class="1xx"} 0 sgc_server_responses_total{class="2xx"} 47980 sgc_server_responses_total{class="3xx"} 12 sgc_server_responses_total{class="4xx"} 214 sgc_server_responses_total{class="5xx"} 13 # HELP sgc_server_request_duration_ms_min Fastest request served, in milliseconds. # TYPE sgc_server_request_duration_ms_min gauge sgc_server_request_duration_ms_min 0 # HELP sgc_server_request_duration_ms_avg Mean request duration, in milliseconds. # TYPE sgc_server_request_duration_ms_avg gauge sgc_server_request_duration_ms_avg 7 # HELP sgc_server_request_duration_ms_max Slowest request served, in milliseconds. # TYPE sgc_server_request_duration_ms_max gauge sgc_server_request_duration_ms_max 412 # HELP sgc_server_endpoint_requests_total HTTP requests by request document. # TYPE sgc_server_endpoint_requests_total counter sgc_server_endpoint_requests_total{endpoint="/api/orders"} 31004 sgc_server_endpoint_requests_total{endpoint="/api/users"} 17215

**Endpoint cardinality:** the per-endpoint counter keeps at most 256 distinct paths in memory. Once that cap is reached every new path is counted under the literal `other`, so a client cannot grow the list without limit just by asking for random documents. Paths are lowercased before they are counted and an empty document is counted as `/`.

**/health output:** a single JSON object with the content type `application/json`. `status` is `ok`, or `degraded` when a CircuitBreaker is assigned and it currently has open breakers.

{"status":"ok","uptime":3600,"connections":12,"requests":48219,"responses":{"1xx":0,"2xx":47980,"3xx":12,"4xx":214,"5xx":13},"latency":{"min":0,"avg":7,"max":412}}

**Active:** collection is on as soon as the component is attached. Set Active = false to suspend the counters without detaching the component; the two endpoints stop answering as well, because both request tests require Active.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TotalRequests: Int64 (read-only)` | `Int64` | `__property long long TotalRequests /* read-only */;` | Read-only number of HTTP requests counted since the component was created or Reset was called. |
| `Status1xx: Int64 (read-only)` | `Int64` | `__property long long Status1xx /* read-only */;` |  |
| `Status2xx: Int64 (read-only)` | `Int64` | `__property long long Status2xx /* read-only */;` |  |
| `Status3xx: Int64 (read-only)` | `Int64` | `__property long long Status3xx /* read-only */;` |  |
| `Status4xx: Int64 (read-only)` | `Int64` | `__property long long Status4xx /* read-only */;` |  |
| `Status5xx: Int64 (read-only)` | `Int64` | `__property long long Status5xx /* read-only */;` |  |
| `LatencyMinMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyMinMs /* read-only */;` |  |
| `LatencyAvgMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyAvgMs /* read-only */;` | Read-only mean request duration in milliseconds, computed from the accumulated total and the request count. |
| `LatencyMaxMs: Cardinal (read-only)` | `Cardinal` | `__property unsigned int LatencyMaxMs /* read-only */;` |  |
| `ActiveConnections: Integer (read-only)` | `Integer` | `__property int ActiveConnections /* read-only */;` | Read-only number of connections currently open on the server that owns the component. |
| `UptimeSeconds: Int64 (read-only)` | `Int64` | `__property long long UptimeSeconds /* read-only */;` | Read-only number of seconds elapsed since the counters started or were last reset. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Turns the collection of statistics on or off without detaching the component from the server. |
| `Endpoints: TsgcHTTPServerStatsEndpoints_Options` | [TsgcHTTPServerStatsEndpoints_Options](../types/TsgcHTTPServerStatsEndpoints_Options.md) | `__property TsgcHTTPServerStatsEndpoints_Options * Endpoints;` | Switches and paths of the two built-in endpoints, /metrics and /health; both are disabled by default. |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` |  |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` |  |
| `CircuitBreaker: TsgcWSCircuitBreaker` | [TsgcWSCircuitBreaker](../types/TsgcWSCircuitBreaker.md) | `__property TsgcWSCircuitBreaker * CircuitBreaker;` |  |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStats: TsgcHTTPServerStatsEvent` | [TsgcHTTPServerStatsEvent](../types/TsgcHTTPServerStatsEvent.md) | `__property TsgcHTTPServerStatsEvent OnStats;` | Fires after every request has been counted, so the updated counters can be read from the component passed to the handler. |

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

| Methods | Description |
| --- | --- |
| `RegisterRequest` | Records one served request: the request document, the response status code and the time it took in milliseconds. |
| `Reset` | Clears every counter and the per-endpoint list, and restarts the uptime clock. |
| `GetMetricsText` | Builds the body served by the /metrics endpoint, in Prometheus text exposition format version 0.0.4. |
| `GetHealthJSON` | Builds the body served by the /health endpoint, a single JSON object with the current status and counters. |
| `GetEndpointStats` | Fills a TStrings with one path=count line per counted request document, for a report or an admin console. |

## Method details

### RegisterRequest

Records one served request: the request document, the response status code and the time it took in milliseconds.

```pascal
procedure RegisterRequest(const aPath: string; aStatusCode: Integer; aElapsedMs: Cardinal);
```

```cpp
void __fastcall RegisterRequest(const UnicodeString aPath, int aStatusCode, unsigned int aElapsedMs);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPath` | `const string` | Request document that was served, for example `/api/orders`. It is lowercased before it is counted, and an empty value is counted as `/`. |
| `aStatusCode` | `Integer` | Status code of the response. Its hundreds digit selects the counter that is incremented: 1 for Status1xx, 2 for Status2xx, and so on up to 5 for Status5xx. |
| `aElapsedMs` | `Cardinal` | Time the request took, in milliseconds. It feeds the minimum, mean and maximum latency, and the accumulated time of the per-endpoint counter. |

**Remarks**

RegisterRequest is the only entry point that moves the counters. The server calls it once for every request it serves, so you rarely call it yourself; call it when you serve requests through a channel of your own and want them to show up in the same metrics.

The call returns immediately, without touching anything, while Active is `False`. Otherwise it increments TotalRequests, increments the status-class counter selected by `aStatusCode` (a code outside the 100..599 range only increments the total), updates the minimum, maximum and accumulated latency, and increments the counter of the endpoint named by `aPath`. The per-endpoint list is capped at 256 distinct paths: once the cap is reached, every new path is counted under the literal `other`, so a client cannot grow the list without limit by asking for random documents.

All of that happens inside a critical section, so the method is safe to call from several connection threads at once. The OnStats event is fired afterwards, outside the lock, so the handler is free to read any property of the component without deadlocking. Keep the handler short: it runs on the thread that served the request.

**Example**

```pascal
oStats := TsgcHTTPServerStats.Create(nil);
oServer.ServerStats := oStats;
// ... count a request served outside the server pipeline
vStart := sgcGetTicks;
DoServeMyRequest;
oStats.RegisterRequest('/api/orders', 200, sgcGetTicks - vStart);
```

```cpp
oStats = new TsgcHTTPServerStats(this);
oServer->ServerStats = oStats;
// ... count a request served outside the server pipeline
unsigned int vStart = GetTickCount();
DoServeMyRequest();
oStats->RegisterRequest("/api/orders", 200, GetTickCount() - vStart);
```

### Reset

Clears every counter and the per-endpoint list, and restarts the uptime clock.

```pascal
procedure Reset;
```

```cpp
void __fastcall Reset();
```

**Remarks**

Reset puts TotalRequests, the five status-class counters and the three latency figures back to zero, frees the per-endpoint counters and empties the list, and sets the start time to now so UptimeSeconds counts from this moment again. It is what the constructor calls to put a freshly created component into a known state.

ActiveConnections is the one value that is **not** cleared: the connections that are open stay open, so zeroing that gauge would report a state that is not real. It keeps whatever the server last reported.

The whole operation runs inside the same critical section that updates the counters, so it is safe to call while the server is serving; a request being counted at that instant either lands entirely before or entirely after the reset. Use it to start a new measurement window, for example at the beginning of a load test or once a day from a scheduler. Note that resetting breaks the monotonicity a Prometheus counter is expected to have, so a scraper will read it as a counter restart.

**Example**

```pascal
oStats := TsgcHTTPServerStats.Create(nil);
oServer.ServerStats := oStats;
// ... start a clean measurement window before a load test
oStats.Reset;
RunLoadTest;
Memo1.Lines.Add('requests: ' + IntToStr(oStats.TotalRequests));
```

```cpp
oStats = new TsgcHTTPServerStats(this);
oServer->ServerStats = oStats;
// ... start a clean measurement window before a load test
oStats->Reset();
RunLoadTest();
Memo1->Lines->Add("requests: " + IntToStr(oStats->TotalRequests));
```

### GetMetricsText

Builds the body served by the /metrics endpoint, in Prometheus text exposition format version 0.0.4.

```pascal
function GetMetricsText: string;
```

```cpp
UnicodeString __fastcall GetMetricsText();
```

**Remarks**

GetMetricsText renders the current counters as Prometheus text exposition format version 0.0.4, with **LF line endings** and one HELP and TYPE comment before every metric. The matching content type is `text/plain; version=0.0.4; charset=utf-8`, published as the `CS_STATS_CONTENT_TYPE_METRICS` constant. A Prometheus server scrapes the endpoint directly, with no exporter in between.

You rarely call the method yourself: when `Endpoints.Metrics.Enabled` is `True`, the server calls it for you and answers the configured path with the result. Call it directly when you want to log the metrics, push them somewhere else, or serve them from a path of your own.

These metric names are always emitted: `sgc_server_uptime_seconds` (gauge), `sgc_server_active_connections` (gauge), `sgc_server_requests_total` (counter), `sgc_server_responses_total` (counter, with the label `class` taking the values `1xx`, `2xx`, `3xx`, `4xx` and `5xx`), `sgc_server_request_duration_ms_min`, `sgc_server_request_duration_ms_avg` and `sgc_server_request_duration_ms_max` (gauges), and `sgc_server_endpoint_requests_total` (counter, with the label `endpoint` holding the request document). The per-endpoint series is capped at 256 distinct paths and everything past the cap is bucketed under the literal `other`.

Four more blocks are appended only when the matching optional component is assigned: `sgc_ratelimiter_*` for a RateLimiter, `sgc_firewall_*` for a Firewall, `sgc_apikey_*` for an APIKeyManager and `sgc_circuitbreaker_*` for a CircuitBreaker. Their values are read from those components, they are not duplicated here. The server counters are read under a single lock, so a scrape never blocks the request threads for longer than the render itself.

**Example**

```pascal
oStats := TsgcHTTPServerStats.Create(nil);
oStats.Endpoints.Metrics.Enabled := true;
oServer.ServerStats := oStats;
// ... dump the same body the /metrics endpoint returns
Memo1.Lines.Text := oStats.GetMetricsText;
```

```cpp
oStats = new TsgcHTTPServerStats(this);
oStats->Endpoints->Metrics->Enabled = true;
oServer->ServerStats = oStats;
// ... dump the same body the /metrics endpoint returns
Memo1->Lines->Text = oStats->GetMetricsText();
```

### GetHealthJSON

Builds the body served by the /health endpoint, a single JSON object with the current status and counters.

```pascal
function GetHealthJSON: string;
```

```cpp
UnicodeString __fastcall GetHealthJSON();
```

**Remarks**

GetHealthJSON returns one flat JSON object, always with the same members and in the same order, so a load balancer or an orchestrator probe can parse it without any schema negotiation. The matching content type is `application/json`, published as the `CS_STATS_CONTENT_TYPE_HEALTH` constant. The exact shape is:

```json
{"status":"ok","uptime":N,"connections":N,"requests":N,"responses":{"1xx":N,"2xx":N,"3xx":N,"4xx":N,"5xx":N},"latency":{"min":N,"avg":N,"max":N}}
```

`status` is `ok`, or `degraded` when a CircuitBreaker component is assigned and it currently has open breakers. That is the only failure signal the component reports: an open breaker means part of the server is not answering. With no CircuitBreaker assigned the status is always `ok`, so the endpoint is a liveness probe rather than a readiness probe.

`uptime` is in seconds, the three `latency` members are in milliseconds, and `connections` is the number of connections open on the server when the object was built. You rarely call the method yourself: when `Endpoints.Health.Enabled` is `True`, the server calls it for you and answers the configured path with the result.

**Example**

```pascal
oStats := TsgcHTTPServerStats.Create(nil);
oStats.Endpoints.Health.Enabled := true;
oServer.ServerStats := oStats;
// ... dump the same body the /health endpoint returns
Memo1.Lines.Add(oStats.GetHealthJSON);
```

```cpp
oStats = new TsgcHTTPServerStats(this);
oStats->Endpoints->Health->Enabled = true;
oServer->ServerStats = oStats;
// ... dump the same body the /health endpoint returns
Memo1->Lines->Add(oStats->GetHealthJSON());
```

### GetEndpointStats

Fills a TStrings with one path=count line per counted request document, for a report or an admin console.

```pascal
procedure GetEndpointStats(aList: TStrings);
```

```cpp
void __fastcall GetEndpointStats(TStrings * aList);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aList` | `TStrings` | List that receives the result. It is cleared first and then filled with one `path=count` pair per endpoint. The list stays owned by the caller, and a `nil` value is ignored. |

**Remarks**

GetEndpointStats takes a read-only snapshot of the per-endpoint counters. Every line has the `name=value` shape, so the caller reads them with `Names[]` and `ValueFromIndex[]` instead of parsing anything. Paths were lowercased when they were counted, and a request with an empty document was counted as `/`.

The list is filled under the same lock the counters are updated with, so the snapshot is consistent even while the server is serving, and it is safe to call from any thread. The lines are ordered by path, because the internal list is kept sorted.

The number of distinct paths is capped at 256. Once the cap is reached, every new path is counted under the literal `other`, which then appears in the list as one more line: it is the bucket that keeps a client from growing the list without limit just by asking for random documents. If you see `other` with a large count, the server is being asked for many different documents and the per-path breakdown is no longer complete. Reset empties the list and the cap starts over.

**Example**

```pascal
oList := TStringList.Create;
try
  oStats.GetEndpointStats(oList);
  for i := 0 to oList.Count - 1 do
    Memo1.Lines.Add(oList.Names[i] + ' -> ' + oList.ValueFromIndex[i]);
finally
  oList.Free;
end;
```

```cpp
TStringList *oList = new TStringList();
try
{
  oStats->GetEndpointStats(oList);
  for (int i = 0; i < oList->Count; i++)
    Memo1->Lines->Add(oList->Names[i] + " -> " + oList->ValueFromIndex[i]);
}
__finally
{
  oList->Free();
}
```


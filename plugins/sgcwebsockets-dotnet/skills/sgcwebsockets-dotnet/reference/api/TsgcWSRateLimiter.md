# TsgcWSRateLimiter

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_RateLimiter

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSRateLimiter implements a full-featured rate limiting component that protects server endpoints from excessive traffic, abuse and scraping.

TsgcWSRateLimiter implements a full-featured rate limiting component that protects server endpoints from excessive traffic, abuse and scraping. It supports three algorithms (Token Bucket, Sliding Window, Fixed Window), scoped rules (per IP, per API key, per user, per endpoint), long-term quotas (hour / day / month), burst protection, a configurable HTTP 429 response shape and real-time statistics. Internal state can be persisted to a file or stream so counters survive restarts.

The rate limiter integrates automatically with server components through the **RateLimiter** property available on TsgcWebSocketHTTPServer and TsgcWSServer_HTTPAPI. Once assigned, it evaluates every connection and every message without requiring manual event wiring.

**Quick Start**

**1.** Drop a **TsgcWSRateLimiter** component on the form.

**2.** Enable one or more strategies and scopes (see the per-section documentation below).

**3.** Assign the rate limiter to a server component:

sgcWebSocketHTTPServer1.RateLimiter := sgcWSRateLimiter1;

**4.** Start the server. The rate limiter automatically evaluates every connection and message, rejects excess traffic with HTTP 429 and updates its statistics counters.

**Top-level Properties**

**What it does:** Master switch for the component and optional storage file used by the state-persistence methods. When Enabled is False every public method short-circuits to "allowed" and no counters are updated.

**When to use it:** Disable the rate limiter at runtime during a controlled load test or during a maintenance window without unassigning it from the server. Set StorageFile so counters survive an application restart — for example a rolling Token Bucket continues refilling from where it stopped instead of starting fresh and accepting a huge burst.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Master switch. When False, IsAllowed / Consume / IsConnectionAllowed / IsMessageAllowed always return True and no counters are updated. |
| StorageFile | string | ‘’ | Optional file path used by SaveStateToFile / LoadStateFromFile for counter persistence across restarts. |

```csharp
    rateLimiter.Enabled = true;
    rateLimiter.StorageFile = "ratelimit.dat";
    rateLimiter.LoadStateFromFile(rateLimiter.StorageFile);
```

**TokenBucket Strategy**

**What it does:** Maintains a bucket of up to Capacity tokens per key. The bucket refills at RefillRate tokens every RefillIntervalMs milliseconds. Each request consumes one token (or the Cost argument passed to Consume). When the bucket is empty the request is rejected and a RetryAfterSec hint is computed from the refill schedule.

**When to use it:** The API advertises an average rate of 10 req/sec but you want to let well-behaved clients burst up to 50 requests back-to-back without being throttled. A Token Bucket with Capacity=50 and RefillRate=10 per 1000 ms lets a client send 50 requests instantly, then forces them down to 10 req/sec until the bucket refills.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Token Bucket algorithm as the global default strategy. |
| Capacity | Integer | 100 | Maximum number of tokens the bucket can hold. Controls the maximum burst size. |
| RefillRate | Integer | 10 | Number of tokens added to the bucket every RefillIntervalMs. |
| RefillIntervalMs | Integer | 1000 | Refill period in milliseconds. Together with RefillRate determines the sustained request rate. |

```csharp
    // Average 10 req/sec, bursts up to 50
    rateLimiter.TokenBucket.Enabled = true;
    rateLimiter.TokenBucket.Capacity = 50;
    rateLimiter.TokenBucket.RefillRate = 10;
    rateLimiter.TokenBucket.RefillIntervalMs = 1000;
    // First 50 requests succeed immediately; afterwards throttled to 10/sec until refill
```

**SlidingWindow Strategy**

**What it does:** Stores a timestamp for every request and counts the timestamps that fall within a rolling window of WindowSec seconds. Rejects when the count would exceed MaxRequests. The window slides continuously, so there is no hard reset moment where a burst can slip through.

**When to use it:** You publish a strict SLA guaranteeing "no more than 100 requests in any 60-second rolling window". Fixed Window would let a client fire 100 requests at 12:00:59 and another 100 at 12:01:00 (200 within one second). Sliding Window prevents that and enforces the SLA exactly.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Sliding Window algorithm as the global default strategy. |
| WindowSec | Integer | 60 | Size of the rolling window in seconds. |
| MaxRequests | Integer | 1000 | Maximum number of requests permitted within any WindowSec-wide rolling window. |

```csharp
    // Strict SLA: max 100 requests in any rolling 60 seconds
    rateLimiter.SlidingWindow.Enabled = true;
    rateLimiter.SlidingWindow.WindowSec = 60;
    rateLimiter.SlidingWindow.MaxRequests = 100;
    // Client that sends a burst of 100 requests near t=59s will be throttled at t=60s
```

**FixedWindow Strategy**

**What it does:** Counts requests within a fixed clock window of WindowSec seconds and resets the counter to zero at the window boundary. The simplest algorithm and the cheapest memory-wise; however it can allow up to 2×MaxRequests in a short period around a boundary crossing.

**When to use it:** Billing-style quotas like "1000 requests per hour, counter resets on the hour". Customers expect a clearly visible reset time, and the minor boundary-burst behavior is acceptable because the billing unit is the hour, not the rolling minute.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Fixed Window algorithm as the global default strategy. |
| WindowSec | Integer | 60 | Size of the fixed window in seconds. The counter resets to 0 when the window elapses. |
| MaxRequests | Integer | 1000 | Maximum number of requests permitted within a single fixed window. |

```csharp
    // Billing-style: 1000 requests per hour, resets on the hour
    rateLimiter.FixedWindow.Enabled = true;
    rateLimiter.FixedWindow.WindowSec = 3600;
    rateLimiter.FixedWindow.MaxRequests = 1000;
```

**PerIP**

**What it does:** Defines a rate limit scoped to the source IP address. When a request key does not match PerAPIKey / PerUser / PerEndpoint, PerIP becomes the active rule and overrides the global Token/Sliding/Fixed defaults. Each IP gets its own independent counter.

**When to use it:** A public API with many clients. Without PerIP a single noisy client can consume the global budget and starve everyone else. Give every IP its own bucket (for example 100 requests per minute) so one client cannot affect others.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables per-IP rate limiting. |
| MaxRequests | Integer | 100 | Maximum requests per window (or bucket capacity when Strategy is rlsTokenBucket). |
| WindowSec | Integer | 60 | Window size in seconds. For Token Bucket also used to derive the refill rate (MaxRequests / WindowSec tokens per second). |
| Strategy | TsgcRateLimitStrategy | rlsTokenBucket | Algorithm used for this scope: rlsTokenBucket, rlsSliding or rlsFixed. |

```csharp
    // Every client IP gets its own 100 req/min bucket
    rateLimiter.PerIP.Enabled = true;
    rateLimiter.PerIP.Strategy = RateLimitStrategy.TokenBucket;
    rateLimiter.PerIP.MaxRequests = 100;
    rateLimiter.PerIP.WindowSec = 60;
```

**PerAPIKey**

**What it does:** Same semantics as PerIP but scoped to an API-key identifier. The component recognizes keys that start with the prefix `apikey:` as API-key-scoped. Designed to integrate with TsgcWSAPIKeyManager so every customer gets an independent rate budget regardless of source IP.

**When to use it:** SaaS with tiered pricing. Every customer has their own API key and their own quota independent of where they connect from. Use PerAPIKey as the default tier and differentiate customer tiers (Free / Pro / Enterprise) either through a PerEndpoint rule keyed by path prefix or by overriding the decision inside the OnThrottled event handler.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables per-API-key rate limiting. |
| MaxRequests | Integer | 100 | Maximum requests per window (or bucket capacity for Token Bucket). |
| WindowSec | Integer | 60 | Window size in seconds. |
| Strategy | TsgcRateLimitStrategy | rlsTokenBucket | Algorithm used for this scope. |

```csharp
    // Default API-key tier: 1000 req/min
    rateLimiter.PerAPIKey.Enabled = true;
    rateLimiter.PerAPIKey.Strategy = RateLimitStrategy.Sliding;
    rateLimiter.PerAPIKey.MaxRequests = 1000;
    rateLimiter.PerAPIKey.WindowSec = 60;
    // Tier-differentiation can be done via PerEndpoint rules or OnThrottled
```

**PerUser**

**What it does:** Same structure as PerIP / PerAPIKey but keyed by an application-defined user identifier. The component recognizes keys that start with the prefix `user:` as user-scoped. Useful when a single user may connect from multiple devices or IPs and you want a single shared budget for that user.

**When to use it:** Authenticated web / mobile app. User `alice@example.com` is allowed 1000 requests per day regardless of whether she calls from her phone, laptop or work desktop. Aggregating by IP would double-count; aggregating by user gives the budget you actually want to bill against.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables per-user rate limiting. |
| MaxRequests | Integer | 100 | Maximum requests per window (or bucket capacity for Token Bucket). |
| WindowSec | Integer | 60 | Window size in seconds. |
| Strategy | TsgcRateLimitStrategy | rlsTokenBucket | Algorithm used for this scope. |

```csharp
    // 1000 requests/day per authenticated user across all their devices
    rateLimiter.PerUser.Enabled = true;
    rateLimiter.PerUser.Strategy = RateLimitStrategy.Fixed;
    rateLimiter.PerUser.MaxRequests = 1000;
    rateLimiter.PerUser.WindowSec = 86400;
    // Pass keys like "user:alice@example.com" to Consume / IsAllowed
```

**PerEndpoint**

**What it does:** Collection of pattern-based rules. Each item has its own Pattern (wildcards `*` and `?` supported), Strategy, MaxRequests and WindowSec. The first enabled item whose pattern matches the key wins — no further items are evaluated. Takes precedence over PerAPIKey, PerUser and PerIP.

**When to use it:** You have an expensive endpoint `/api/v1/expensive-report` that must be limited to 10 req/min per client, while a cheap status endpoint `/api/v1/status` allows 1000 req/min. Different endpoints have different budgets — configure one PerEndpoint item per path pattern.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the PerEndpoint rule set. When False no items are evaluated. |
| Rules | TCollection | empty | Collection of TsgcRateLimitRuleItem. Order matters — first match wins. |

Each **TsgcRateLimitRuleItem** exposes:

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Name | string | ‘’ | Friendly name shown in the object inspector. |
| Enabled | Boolean | True | Disables this item without deleting it. |
| Pattern | string | ‘’ | Wildcard pattern matched against the key (case-insensitive). Supports `*` and `?`. |
| MaxRequests | Integer | 100 | Maximum requests per window / bucket capacity. |
| WindowSec | Integer | 60 | Window size in seconds. |
| Strategy | TsgcRateLimitStrategy | rlsTokenBucket | Algorithm to use for matched requests. |

```csharp
    rateLimiter.PerEndpoint.Enabled = true;

    var ruleReport = rateLimiter.PerEndpoint.Rules.Add();
    ruleReport.Name = "expensive-report";
    ruleReport.Pattern = "*/api/v1/expensive-report*";
    ruleReport.Strategy = RateLimitStrategy.Sliding;
    ruleReport.MaxRequests = 10;
    ruleReport.WindowSec = 60;

    var ruleStatus = rateLimiter.PerEndpoint.Rules.Add();
    ruleStatus.Name = "status";
    ruleStatus.Pattern = "*/api/v1/status*";
    ruleStatus.Strategy = RateLimitStrategy.TokenBucket;
    ruleStatus.MaxRequests = 1000;
    ruleStatus.WindowSec = 60;
```

**Quotas**

**What it does:** Long-term caps that persist beyond the rolling / refilling window of the main strategy. Each item caps how many requests a key (or the whole system) may make within a calendar period (qpHour, qpDay or qpMonth). Once the Limit is reached the request is rejected and the OnQuotaExceeded event fires.

**When to use it:** Free-tier plan limited to 10,000 requests per month hard cap. The rolling token bucket still smooths short-term traffic, but when the monthly quota is exhausted every further call fails until the next calendar month.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the quota rule set. When False no items are evaluated. |
| Quotas | TCollection | empty | Collection of TsgcRateLimitQuotaItem. All enabled items are evaluated in order. |

Each **TsgcRateLimitQuotaItem** exposes:

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Name | string | ‘’ | Friendly name reported in OnQuotaExceeded and in Result.Reason ("quota:Name"). |
| Enabled | Boolean | True | Disables this quota without deleting it. |
| Scope | TsgcRateLimitQuotaScope | qscPerKey | qscPerKey counts independently per key; qscGlobal counts across all keys combined. |
| Period | TsgcRateLimitQuotaPeriod | qpHour | qpHour, qpDay or qpMonth. Counter resets automatically at the start of each period. |
| Limit | Int64 | 10000 | Maximum requests permitted within the period. |

```csharp
    rateLimiter.Quotas.Enabled = true;

    var quota = rateLimiter.Quotas.Quotas.Add();
    quota.Name = "free-tier-monthly";
    quota.Scope = QuotaScope.PerKey;
    quota.Period = QuotaPeriod.Month;
    quota.Limit = 10000;
```

**BurstProtection**

**What it does:** A short-timescale spike detector that runs in parallel with the main strategy. If more than BurstThreshold requests arrive from the same key within BurstWindowMs milliseconds, the key is placed in a cooldown for CooldownSec seconds during which every request is rejected — even if the main strategy would have allowed them.

**When to use it:** Detect scraper and scanner clients that flood a server with 100+ requests in 100 ms bursts but stay under a per-minute limit. Burst protection catches this machine-gun pattern that a human user never produces.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the burst detector. |
| BurstThreshold | Integer | 50 | Number of requests within BurstWindowMs that triggers a cooldown. |
| BurstWindowMs | Integer | 500 | Burst observation window in milliseconds. |
| CooldownSec | Integer | 30 | Duration of the cooldown period after a burst is detected. During cooldown every request is rejected. |

```csharp
    // More than 50 requests in 500ms triggers a 30-second cooldown
    rateLimiter.BurstProtection.Enabled = true;
    rateLimiter.BurstProtection.BurstThreshold = 50;
    rateLimiter.BurstProtection.BurstWindowMs = 500;
    rateLimiter.BurstProtection.CooldownSec = 30;
```

**Response**

**What it does:** Configures the shape of the HTTP response returned to clients when a request is throttled. Controls the status code, the body message and whether `Retry-After` and `X-RateLimit-*` headers are added to the response.

**When to use it:** You want well-behaved clients to back off correctly. Return the standard 429 status with a `Retry-After` header indicating how long they should wait, and include `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` so clients can pace themselves proactively instead of reacting to rejections.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| StatusCode | Integer | 429 | HTTP status code returned for throttled requests. Use 429 (standard) or 503 for maintenance-style rejection. |
| Message | string | "Too Many Requests" | Body of the HTTP response for throttled requests. |
| RetryAfterHeader | Boolean | True | When True adds a `Retry-After` header with the computed retry delay in seconds. |
| IncludeRateLimitHeaders | Boolean | True | When True adds `X-RateLimit-Limit` / `X-RateLimit-Remaining` / `X-RateLimit-Reset` headers to every response. |

```csharp
    rateLimiter.Response.StatusCode = 429;
    rateLimiter.Response.Message = "Too Many Requests — please slow down";
    rateLimiter.Response.RetryAfterHeader = true;
    rateLimiter.Response.IncludeRateLimitHeaders = true;
```

**Stats**

**What it does:** Read-only counter object that exposes live statistics about the rate limiter. All counters are updated atomically inside the component's internal critical section.

**When to use it:** Live dashboard in an admin UI. Poll Stats from a TTimer and paint the current TotalRequests / TotalThrottled / ActiveKeys in labels, gauges or charts so operators can see traffic pressure in real time.

| **Property** | **Type** | **Description** |
| --- | --- | --- |
| TotalRequests | Int64 | Total number of requests evaluated since the last Reset. |
| TotalThrottled | Int64 | Total number of requests rejected by the strategy or burst protection. |
| TotalQuotaExceeded | Int64 | Total number of requests rejected because a quota was reached. |
| ActiveKeys | Integer | Number of keys currently tracked (buckets + window counters + active connections). |
| Uptime | Int64 | Seconds since the stats object was last reset. |

```csharp
    // Poll from a Timer and update a dashboard
    private void StatsTimer_Tick(object sender, EventArgs e)
    {
        labelRequests.Text = $"Requests: {rateLimiter.Stats.TotalRequests}";
        labelThrottled.Text = $"Throttled: {rateLimiter.Stats.TotalThrottled}";
        labelActiveKeys.Text = $"Active keys: {rateLimiter.Stats.ActiveKeys}";
        labelUptime.Text = $"Uptime: {rateLimiter.Stats.Uptime} s";
    }
```

**Events**

**OnThrottled:** Fired when a request is rejected by the strategy or burst protection. Provides the key (IP, API key or user) and the reason string ("token_bucket", "sliding_window", "fixed_window", "burst", "connection_rate" or "message_rate"). The Allow parameter (var Boolean) lets you override the decision and let the request through anyway.

**OnQuotaExceeded:** Fired when a long-term quota is reached. Provides the key and the Name of the quota that was exceeded.

**OnStateChange:** Fired when the Token Bucket size changes for a key. Provides the key together with the old and new bucket sizes. Useful for telemetry, debugging and real-time visualizations.

**Public Methods**

| **Method** | **Description** |
| --- | --- |
| IsAllowed(Key, Cost) | Returns True if a request of the given Cost (default 1) is allowed for the specified key. |
| Consume(Key, Cost) | Attempts to consume Cost tokens and returns a TsgcRateLimitResult (Allowed, Remaining, RetryAfterSec, Reason). |
| Reset(Key) | Clears the counters for the specified key. |
| ResetAll | Clears all internal counters for every tracked key and resets the Stats object. |
| GetRemaining(Key) | Returns the number of requests still available for the specified key. |
| GetRetryAfter(Key) | Returns the number of seconds the caller should wait before retrying. |
| SaveStateToFile(FileName) | Persists all buckets and counters to the given file. |
| LoadStateFromFile(FileName) | Restores buckets and counters previously saved to a file. |
| SaveStateToStream(Stream) | Persists the internal state to an arbitrary stream. |
| LoadStateFromStream(Stream) | Restores the internal state from an arbitrary stream. |
| IsConnectionAllowed(IP) | Server-integration hook. Returns True if a new connection from IP passes rate limiting. Called automatically by the server. |
| IsMessageAllowed(IP, Message) | Server-integration hook. Returns True if a message from IP passes rate limiting. Called automatically by the server. |
| RegisterConnection(IP) | Registers a new connection for tracking. Called automatically. |
| UnregisterConnection(IP) | Removes a connection from tracking. Called automatically on disconnect. |

**Automatic Integration**

When assigned to a server's RateLimiter property, the component automatically:

- **On new connection:** Calls IsConnectionAllowed to evaluate PerIP, burst protection and the global strategy. Rejects the connection with HTTP 429 before the OnConnect event if the limit is exceeded. Calls RegisterConnection to track the client.
- **On message received:** Calls IsMessageAllowed to check PerIP, PerEndpoint, PerAPIKey, PerUser, quotas and burst protection. Disconnects or rejects the message when the limit is exceeded.
- **On disconnect:** Calls UnregisterConnection to release tracking resources.

**Complete Example**

```csharp
    // Enable rate limiter on server
    server.RateLimiter.Enabled = true;

    // Global Token Bucket: 50 burst, 10/sec sustained
    server.RateLimiter.TokenBucket.Enabled = true;
    server.RateLimiter.TokenBucket.Capacity = 50;
    server.RateLimiter.TokenBucket.RefillRate = 10;
    server.RateLimiter.TokenBucket.RefillIntervalMs = 1000;

    // Per-IP sliding window: 60 requests per minute per IP
    server.RateLimiter.PerIP.Enabled = true;
    server.RateLimiter.PerIP.Strategy = RateLimitStrategy.Sliding;
    server.RateLimiter.PerIP.MaxRequests = 60;
    server.RateLimiter.PerIP.WindowSec = 60;

    // Per-endpoint: expensive report endpoint = 10 req/min
    server.RateLimiter.PerEndpoint.Enabled = true;
    var rule = server.RateLimiter.PerEndpoint.Rules.Add();
    rule.Name = "expensive-report";
    rule.Pattern = "*/api/v1/expensive-report*";
    rule.Strategy = RateLimitStrategy.Sliding;
    rule.MaxRequests = 10;
    rule.WindowSec = 60;

    // Burst protection: 50 requests in 500ms triggers 30s cooldown
    server.RateLimiter.BurstProtection.Enabled = true;
    server.RateLimiter.BurstProtection.BurstThreshold = 50;
    server.RateLimiter.BurstProtection.BurstWindowMs = 500;
    server.RateLimiter.BurstProtection.CooldownSec = 30;

    // Monthly quota per API key: 10000 requests/month
    server.RateLimiter.Quotas.Enabled = true;
    var quota = server.RateLimiter.Quotas.Quotas.Add();
    quota.Name = "free-tier-monthly";
    quota.Scope = RateLimitQuotaScope.PerKey;
    quota.Period = RateLimitQuotaPeriod.Month;
    quota.Limit = 10000;

    // HTTP 429 response with Retry-After and X-RateLimit-* headers
    server.RateLimiter.Response.StatusCode = 429;
    server.RateLimiter.Response.Message = "Too Many Requests";
    server.RateLimiter.Response.RetryAfterHeader = true;
    server.RateLimiter.Response.IncludeRateLimitHeaders = true;

    // Persist state across restarts
    server.RateLimiter.StorageFile = "ratelimit.dat";
    server.RateLimiter.LoadStateFromFile("ratelimit.dat");

    // Handle throttled events
    server.RateLimiter.OnThrottled += (sender, e) =>
    {
        Log("Throttled " + e.Key + ": " + e.Reason);
    };

    // Handle quota exhausted events
    server.RateLimiter.OnQuotaExceeded += (sender, e) =>
    {
        Log("Quota " + e.QuotaName + " exceeded for " + e.Key);
    };
```

**Thread Safety**

The rate limiter is fully thread-safe. All public methods use internal critical sections and thread-safe counters to protect concurrent access. The component can be shared by multiple server instances and accessed from any thread (server event handlers, timer threads, background workers) without external synchronization.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcRateLimitBurst BurstProtection { get; }` | [TsgcRateLimitBurst](../types/TsgcRateLimitBurst.md) | Short-timescale spike detector that puts abusive keys into a cooldown. |
| `bool Enabled { get; set; }` | `bool` | Master switch that turns the entire rate limiter on or off. |
| `TsgcRateLimitFixedWindow FixedWindow { get; }` | [TsgcRateLimitFixedWindow](../types/TsgcRateLimitFixedWindow.md) | Fixed Window algorithm configuration: MaxRequests inside a clock-aligned WindowSec. |
| `string LastError { get; }` | `string` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcRateLimitRule PerAPIKey { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | Rate-limit rule scoped to an API-key identifier (keys prefixed `apikey:`). |
| `TsgcRateLimitRuleList PerEndpoint { get; }` | [TsgcRateLimitRuleList](../types/TsgcRateLimitRuleList.md) | Collection of pattern-based rules matched by wildcard against the request key. |
| `TsgcRateLimitRule PerIP { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | Rate-limit rule scoped to the source IP address. |
| `TsgcRateLimitRule PerUser { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | Rate-limit rule scoped to a user identifier (keys prefixed `user:`). |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcRateLimitQuotaList Quotas { get; }` | [TsgcRateLimitQuotaList](../types/TsgcRateLimitQuotaList.md) | Long-term caps (hour/day/month) evaluated on top of the main strategy. |
| `TsgcRateLimitResponse Response { get; }` | [TsgcRateLimitResponse](../types/TsgcRateLimitResponse.md) | Shape of the HTTP response returned for throttled requests (status, body, headers). |
| `TsgcRateLimitSlidingWindow SlidingWindow { get; }` | [TsgcRateLimitSlidingWindow](../types/TsgcRateLimitSlidingWindow.md) | Sliding Window algorithm configuration: MaxRequests over a rolling WindowSec. |
| `TsgcRateLimitStats Stats { get; }` | [TsgcRateLimitStats](../types/TsgcRateLimitStats.md) | Read-only counters with live statistics about evaluated and throttled requests. |
| `string StorageFile { get; set; }` | `string` | Optional file path used by the state-persistence methods. |
| `TsgcRateLimitTokenBucket TokenBucket { get; }` | [TsgcRateLimitTokenBucket](../types/TsgcRateLimitTokenBucket.md) | Token Bucket algorithm configuration: capacity plus refill rate for smooth bursts. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnQuotaExceeded` | [TsgcRateLimitOnQuotaExceeded](../types/TsgcRateLimitOnQuotaExceeded.md) | Fired when a long-term quota is reached for a key. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnStateChange` | [TsgcRateLimitOnStateChange](../types/TsgcRateLimitOnStateChange.md) | Fired when the Token Bucket size changes for a key. |
| `OnThrottled` | [TsgcRateLimitOnThrottled](../types/TsgcRateLimitOnThrottled.md) | Fired when a request is rejected by the strategy or burst protection. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcRateLimitResult Consume(string aKey, int aCost)` | [TsgcRateLimitResult](../types/TsgcRateLimitResult.md) | Consumes cost tokens and returns a detailed TsgcRateLimitResult. |
| `void Dispose()` | `void` | |
| `int GetRemaining(string aKey)` | `int` | |
| `int GetRetryAfter(string aKey)` | `int` | |
| `bool IsAllowed(string aKey, int aCost)` | `bool` | Returns True if a request of the given cost is allowed for the specified key. |
| `bool IsConnectionAllowed(string aIP)` | `bool` | Server hook: returns True if a new connection from IP passes rate limiting. |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` | Server hook: returns True if a message from IP passes rate limiting. |
| `void LoadStateFromFile(string aFileName)` | `void` | Restores buckets and counters previously saved to a file. |
| `void LoadStateFromStream(Stream aStream)` | `void` | Restores the internal state from an arbitrary TStream. |
| `void QueueClear()` | `void` | |
| `void RegisterConnection(string aIP)` | `void` | Registers a new connection for tracking (called automatically by the server). |
| `void Reset(string aKey)` | `void` | Clears the counters for a single key. |
| `void ResetAll()` | `void` | Clears every internal counter and resets the Stats object. |
| `void SaveStateToFile(string aFileName)` | `void` | Persists all buckets and counters to the given file. |
| `void SaveStateToStream(Stream aStream)` | `void` | Persists the internal state to an arbitrary TStream. |
| `void SetBurstProtection(TsgcRateLimitBurst aValue)` | `void` | |
| `void SetFixedWindow(TsgcRateLimitFixedWindow aValue)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SetPerAPIKey(TsgcRateLimitRule aValue)` | `void` | |
| `void SetPerEndpoint(TsgcRateLimitRuleList aValue)` | `void` | |
| `void SetPerIP(TsgcRateLimitRule aValue)` | `void` | |
| `void SetPerUser(TsgcRateLimitRule aValue)` | `void` | |
| `void SetQuotas(TsgcRateLimitQuotaList aValue)` | `void` | |
| `void SetResponse(TsgcRateLimitResponse aValue)` | `void` | |
| `void SetSlidingWindow(TsgcRateLimitSlidingWindow aValue)` | `void` | |
| `void SetTokenBucket(TsgcRateLimitTokenBucket aValue)` | `void` | |
| `void UnregisterConnection(string aIP)` | `void` | Removes a connection from tracking (called automatically on disconnect). |

## Method details

### Consume

Consumes cost tokens and returns a detailed TsgcRateLimitResult.

```csharp
TsgcRateLimitResult Consume(string aKey, int aCost);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Rate-limit key to evaluate (IP, `apikey:XXX`, `user:...` or an endpoint path). Used by ResolveRule to pick PerEndpoint / PerAPIKey / PerUser / PerIP, and otherwise falls back to the global strategy. |
| `aCost` | `int` | Number of tokens (or slots) to consume from the budget. Defaults to 1. Use a higher value for expensive operations so a single call counts as several requests. |

**Returns:** A `TsgcRateLimitResult` record with `Allowed` (Boolean), `Remaining` (tokens/slots left), `RetryAfterSec` (seconds the caller should wait) and `Reason` ("token_bucket", "sliding_window", "fixed_window", "burst", "quota:Name" or "" when allowed). (`TsgcRateLimitResult`)

**Remarks**

The core allowance-check primitive. Evaluates, in order, burst protection, the scoped rule (PerEndpoint -> PerAPIKey -> PerUser -> PerIP) or global strategy (TokenBucket -> SlidingWindow -> FixedWindow), then quotas. Updates internal counters, increments Stats, and fires OnThrottled (with an `Allow` var parameter that lets the handler overturn a rejection) or OnQuotaExceeded. Use the returned `RetryAfterSec` to populate the HTTP `Retry-After` header.

### IsAllowed

Returns True if a request of the given cost is allowed for the specified key.

```csharp
bool IsAllowed(string aKey, int aCost);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Rate-limit key to evaluate (for example an IP address, `apikey:XXX` or `user:alice@example.com`). Matching against PerEndpoint/PerAPIKey/PerUser/PerIP is based on this value. |
| `aCost` | `int` | Number of tokens (or window slots) the request should consume. Defaults to 1. Use a higher cost for expensive operations so a single call counts as several against the budget. |

**Returns:** Returns True if the request would be allowed, False if it would be throttled. (`bool`)

**Remarks**

Equivalent to calling Consume(aKey, aCost) and inspecting only the `Allowed` field of the result — but IsAllowed also updates the counters and fires OnThrottled when the request is rejected. Returns True immediately when Enabled is False. Call this from custom request handlers where you do not need the RetryAfterSec / Remaining / Reason fields that Consume returns.

### IsConnectionAllowed

Server hook: returns True if a new connection from IP passes rate limiting.

```csharp
bool IsConnectionAllowed(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | IP address of the incoming connection. Typically the client's peer IP as seen by the server (or the X-Forwarded-For value when a proxy is in front). |

**Returns:** Returns True if the connection should be accepted, False if it should be rejected with HTTP 429. (`bool`)

**Remarks**

Server-integration helper invoked automatically on every new incoming connection when the rate limiter is assigned to a server's `RateLimiter` property. Internally evaluates PerIP, burst protection and the global strategy and increments connection-level counters. Returns True immediately when Enabled is False. You rarely call this directly — use it only from custom transport code that is not covered by the built-in server integration.

### IsMessageAllowed

Server hook: returns True if a message from IP passes rate limiting.

```csharp
bool IsMessageAllowed(string aIP, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | IP address of the client sending the message. Used as the key for PerIP and burst protection. |
| `aMessage` | `string` | Optional message payload or endpoint path. Passed to the PerEndpoint wildcard matcher so per-endpoint rules can see the URL / command being invoked. Defaults to an empty string. |

**Returns:** Returns True if the message should be processed, False if it should be rejected. (`bool`)

**Remarks**

Server-integration helper invoked automatically on every received message when the rate limiter is assigned to a server's `RateLimiter` property. Evaluates PerIP, PerEndpoint, PerAPIKey, PerUser, quotas and burst protection. Returns True immediately when Enabled is False. Use directly only from custom protocol code that is not covered by the built-in server integration.

### LoadStateFromFile

Restores buckets and counters previously saved to a file.

```csharp
void LoadStateFromFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Source file path, typically the same value used in a previous call to SaveStateToFile. The method returns silently if the file does not exist, so it is safe to call at startup before any state has ever been persisted. |

**Remarks**

Opens the file as a TFileStream and delegates to LoadStateFromStream, which clears all current state and rehydrates Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters from the snapshot. Call once at startup (typically after assigning StorageFile) so counters continue from where they left off at the previous shutdown.

### LoadStateFromStream

Restores the internal state from an arbitrary TStream.

```csharp
void LoadStateFromStream(Stream aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `Stream` | Source stream positioned at the first byte produced by a previous SaveStateToStream call. Any TStream descendant is accepted. |

**Remarks**

Clears all current state and rehydrates Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters from the stream. Use this overload (instead of LoadStateFromFile) when the saved state lives in a database BLOB, in shared storage or in memory. The caller owns the stream and is responsible for positioning it before the call and freeing it afterwards.

### RegisterConnection

Registers a new connection for tracking (called automatically by the server).

```csharp
void RegisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | IP address of the client whose connection is being registered. Used as the tracking key inside the internal connection table. |

**Remarks**

Adds the IP to the internal connection-tracking table and increments the `ActiveKeys` counter exposed through Stats. When the rate limiter is assigned to a server's `RateLimiter` property this is called automatically after IsConnectionAllowed returns True. Call it manually only from custom transport code where the built-in integration is not available. Always pair each RegisterConnection with a matching UnregisterConnection on disconnect to avoid stale counters.

### Reset

Clears the counters for a single key.

```csharp
void Reset(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Rate-limit key whose counters should be cleared. Must exactly match the key previously used with IsAllowed / Consume. |

**Remarks**

Clears the Token Bucket, Sliding Window, Fixed Window, burst tracker and connection counter for just this key. The next call for `aKey` starts from a fresh state (full bucket, empty windows). Typical use is to forgive a client after manual review, to drop a stale entry from the internal tables, or inside an admin UI that exposes a "Reset" button per key. Quota counters are shared across keys by period and are not reset by this method — they only reset at the start of each calendar period.

### ResetAll

Clears every internal counter and resets the Stats object.

```csharp
void ResetAll();
```

**Remarks**

Empties the Token Bucket table, Sliding Window table, Fixed Window table, quota counters, burst tracker and connection counter for every tracked key, and calls Stats.Reset so TotalRequests / TotalThrottled / TotalQuotaExceeded / ActiveKeys return to zero and Uptime restarts. Use at administrative reset points (after deploying a new configuration, on a nightly cron or after ingesting a persisted state from LoadStateFromFile that you want to discard).

### SaveStateToFile

Persists all buckets and counters to the given file.

```csharp
void SaveStateToFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Destination file path. The file is overwritten if it exists. Usually the same value as the StorageFile property. |

**Remarks**

Writes a binary snapshot of all Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters to the given file by creating a TFileStream and delegating to SaveStateToStream. Call this at graceful shutdown (and optionally from a periodic timer) so that counters survive a process restart — a rolling Token Bucket continues refilling from where it stopped instead of starting fresh and accepting a huge burst.

### SaveStateToStream

Persists the internal state to an arbitrary TStream.

```csharp
void SaveStateToStream(Stream aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `Stream` | Destination stream. Any TStream descendant is accepted — TFileStream for disk, TMemoryStream for in-memory snapshots, or a TStream wrapping a database BLOB / network socket for centralized state sharing. |

**Remarks**

Writes a binary snapshot of all Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters to the given stream. Format is internal; the produced bytes must be fed back to LoadStateFromStream of a compatible component version. The caller owns the stream and is responsible for creating and freeing it. Use this overload (instead of SaveStateToFile) to persist state to a shared database or to replicate state between nodes.

### UnregisterConnection

Removes a connection from tracking (called automatically on disconnect).

```csharp
void UnregisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | IP address of the client whose connection is being removed from tracking. Must match the value passed to the matching RegisterConnection call. |

**Remarks**

Removes the IP from the internal connection-tracking table and decrements the `ActiveKeys` counter exposed through Stats. Called automatically on disconnect by the built-in server integration. Call it manually only from custom transport code that registered the connection itself — failing to unregister eventually produces a stale `ActiveKeys` value and may trip the connection-rate limits even though no client is actually connected.


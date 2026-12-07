# TsgcWSRateLimiter

unit: sgcWebSocket_Server_RateLimiter
Edition: Professional

Add `sgcWebSocket_Server_RateLimiter` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    sgcWSRateLimiter1.Enabled := True;
    sgcWSRateLimiter1.StorageFile := 'ratelimit.dat';
    sgcWSRateLimiter1.LoadStateFromFile(sgcWSRateLimiter1.StorageFile);
```

```cpp
    sgcWSRateLimiter1->Enabled = true;
    sgcWSRateLimiter1->StorageFile = "ratelimit.dat";
    sgcWSRateLimiter1->LoadStateFromFile(sgcWSRateLimiter1->StorageFile);
```

**TokenBucket Strategy**

**What it does:** Maintains a bucket of up to *Capacity* tokens per key. The bucket refills at *RefillRate* tokens every *RefillIntervalMs* milliseconds. Each request consumes one token (or the Cost argument passed to Consume). When the bucket is empty the request is rejected and a RetryAfterSec hint is computed from the refill schedule.

**When to use it:** The API advertises an average rate of 10 req/sec but you want to let well-behaved clients burst up to 50 requests back-to-back without being throttled. A Token Bucket with Capacity=50 and RefillRate=10 per 1000 ms lets a client send 50 requests instantly, then forces them down to 10 req/sec until the bucket refills.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Token Bucket algorithm as the global default strategy. |
| Capacity | Integer | 100 | Maximum number of tokens the bucket can hold. Controls the maximum burst size. |
| RefillRate | Integer | 10 | Number of tokens added to the bucket every RefillIntervalMs. |
| RefillIntervalMs | Integer | 1000 | Refill period in milliseconds. Together with RefillRate determines the sustained request rate. |

```pascal
    // Average 10 req/sec, bursts up to 50
    sgcWSRateLimiter1.TokenBucket.Enabled := True;
    sgcWSRateLimiter1.TokenBucket.Capacity := 50;
    sgcWSRateLimiter1.TokenBucket.RefillRate := 10;
    sgcWSRateLimiter1.TokenBucket.RefillIntervalMs := 1000;
    // First 50 requests succeed immediately; afterwards throttled to 10/sec until refill
```

```cpp
    // Average 10 req/sec, bursts up to 50
    sgcWSRateLimiter1->TokenBucket->Enabled = true;
    sgcWSRateLimiter1->TokenBucket->Capacity = 50;
    sgcWSRateLimiter1->TokenBucket->RefillRate = 10;
    sgcWSRateLimiter1->TokenBucket->RefillIntervalMs = 1000;
    // First 50 requests succeed immediately; afterwards throttled to 10/sec until refill
```

**SlidingWindow Strategy**

**What it does:** Stores a timestamp for every request and counts the timestamps that fall within a rolling window of *WindowSec* seconds. Rejects when the count would exceed *MaxRequests*. The window slides continuously, so there is no hard reset moment where a burst can slip through.

**When to use it:** You publish a strict SLA guaranteeing "no more than 100 requests in any 60-second rolling window". Fixed Window would let a client fire 100 requests at 12:00:59 and another 100 at 12:01:00 (200 within one second). Sliding Window prevents that and enforces the SLA exactly.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Sliding Window algorithm as the global default strategy. |
| WindowSec | Integer | 60 | Size of the rolling window in seconds. |
| MaxRequests | Integer | 1000 | Maximum number of requests permitted within any WindowSec-wide rolling window. |

```pascal
    // Strict SLA: max 100 requests in any rolling 60 seconds
    sgcWSRateLimiter1.SlidingWindow.Enabled := True;
    sgcWSRateLimiter1.SlidingWindow.WindowSec := 60;
    sgcWSRateLimiter1.SlidingWindow.MaxRequests := 100;
    // Client that sends a burst of 100 requests near t=59s will be throttled at t=60s
```

```cpp
    // Strict SLA: max 100 requests in any rolling 60 seconds
    sgcWSRateLimiter1->SlidingWindow->Enabled = true;
    sgcWSRateLimiter1->SlidingWindow->WindowSec = 60;
    sgcWSRateLimiter1->SlidingWindow->MaxRequests = 100;
    // Client that sends a burst of 100 requests near t=59s will be throttled at t=60s
```

**FixedWindow Strategy**

**What it does:** Counts requests within a fixed clock window of *WindowSec* seconds and resets the counter to zero at the window boundary. The simplest algorithm and the cheapest memory-wise; however it can allow up to 2×MaxRequests in a short period around a boundary crossing.

**When to use it:** Billing-style quotas like "1000 requests per hour, counter resets on the hour". Customers expect a clearly visible reset time, and the minor boundary-burst behavior is acceptable because the billing unit is the hour, not the rolling minute.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the Fixed Window algorithm as the global default strategy. |
| WindowSec | Integer | 60 | Size of the fixed window in seconds. The counter resets to 0 when the window elapses. |
| MaxRequests | Integer | 1000 | Maximum number of requests permitted within a single fixed window. |

```pascal
    // Billing-style: 1000 requests per hour, resets on the hour
    sgcWSRateLimiter1.FixedWindow.Enabled := True;
    sgcWSRateLimiter1.FixedWindow.WindowSec := 3600;
    sgcWSRateLimiter1.FixedWindow.MaxRequests := 1000;
```

```cpp
    // Billing-style: 1000 requests per hour, resets on the hour
    sgcWSRateLimiter1->FixedWindow->Enabled = true;
    sgcWSRateLimiter1->FixedWindow->WindowSec = 3600;
    sgcWSRateLimiter1->FixedWindow->MaxRequests = 1000;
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

```pascal
    // Every client IP gets its own 100 req/min bucket
    sgcWSRateLimiter1.PerIP.Enabled := True;
    sgcWSRateLimiter1.PerIP.Strategy := rlsTokenBucket;
    sgcWSRateLimiter1.PerIP.MaxRequests := 100;
    sgcWSRateLimiter1.PerIP.WindowSec := 60;
```

```cpp
    // Every client IP gets its own 100 req/min bucket
    sgcWSRateLimiter1->PerIP->Enabled = true;
    sgcWSRateLimiter1->PerIP->Strategy = rlsTokenBucket;
    sgcWSRateLimiter1->PerIP->MaxRequests = 100;
    sgcWSRateLimiter1->PerIP->WindowSec = 60;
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

```pascal
    // Default API-key tier: 1000 req/min
    sgcWSRateLimiter1.PerAPIKey.Enabled := True;
    sgcWSRateLimiter1.PerAPIKey.Strategy := rlsSliding;
    sgcWSRateLimiter1.PerAPIKey.MaxRequests := 1000;
    sgcWSRateLimiter1.PerAPIKey.WindowSec := 60;
    // Tier-differentiation can be done via PerEndpoint rules or OnThrottled
```

```cpp
    // Default API-key tier: 1000 req/min
    sgcWSRateLimiter1->PerAPIKey->Enabled = true;
    sgcWSRateLimiter1->PerAPIKey->Strategy = rlsSliding;
    sgcWSRateLimiter1->PerAPIKey->MaxRequests = 1000;
    sgcWSRateLimiter1->PerAPIKey->WindowSec = 60;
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

```pascal
    // 1000 requests/day per authenticated user across all their devices
    sgcWSRateLimiter1.PerUser.Enabled := True;
    sgcWSRateLimiter1.PerUser.Strategy := rlsFixed;
    sgcWSRateLimiter1.PerUser.MaxRequests := 1000;
    sgcWSRateLimiter1.PerUser.WindowSec := 86400;
    // Pass keys like 'user:alice@example.com' to Consume / IsAllowed
```

```cpp
    // 1000 requests/day per authenticated user across all their devices
    sgcWSRateLimiter1->PerUser->Enabled = true;
    sgcWSRateLimiter1->PerUser->Strategy = rlsFixed;
    sgcWSRateLimiter1->PerUser->MaxRequests = 1000;
    sgcWSRateLimiter1->PerUser->WindowSec = 86400;
    // Pass keys like "user:alice@example.com" to Consume / IsAllowed
```

**PerEndpoint**

**What it does:** Collection of pattern-based rules. Each item has its own *Pattern* (wildcards `*` and `?` supported), *Strategy*, *MaxRequests* and *WindowSec*. The first enabled item whose pattern matches the key wins — no further items are evaluated. Takes precedence over PerAPIKey, PerUser and PerIP.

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

```pascal
    sgcWSRateLimiter1.PerEndpoint.Enabled := True;

    with sgcWSRateLimiter1.PerEndpoint.Rules.Add as TsgcRateLimitRuleItem do
    begin
      Name := 'expensive-report';
      Pattern := '*/api/v1/expensive-report*';
      Strategy := rlsSliding;
      MaxRequests := 10;
      WindowSec := 60;
    end;

    with sgcWSRateLimiter1.PerEndpoint.Rules.Add as TsgcRateLimitRuleItem do
    begin
      Name := 'status';
      Pattern := '*/api/v1/status*';
      Strategy := rlsTokenBucket;
      MaxRequests := 1000;
      WindowSec := 60;
    end;
```

```cpp
    sgcWSRateLimiter1->PerEndpoint->Enabled = true;

    TsgcRateLimitRuleItem *ruleReport = (TsgcRateLimitRuleItem*)
      sgcWSRateLimiter1->PerEndpoint->Rules->Add();
    ruleReport->Name = "expensive-report";
    ruleReport->Pattern = "*/api/v1/expensive-report*";
    ruleReport->Strategy = rlsSliding;
    ruleReport->MaxRequests = 10;
    ruleReport->WindowSec = 60;

    TsgcRateLimitRuleItem *ruleStatus = (TsgcRateLimitRuleItem*)
      sgcWSRateLimiter1->PerEndpoint->Rules->Add();
    ruleStatus->Name = "status";
    ruleStatus->Pattern = "*/api/v1/status*";
    ruleStatus->Strategy = rlsTokenBucket;
    ruleStatus->MaxRequests = 1000;
    ruleStatus->WindowSec = 60;
```

**Quotas**

**What it does:** Long-term caps that persist beyond the rolling / refilling window of the main strategy. Each item caps how many requests a key (or the whole system) may make within a calendar period (*qpHour*, *qpDay* or *qpMonth*). Once the *Limit* is reached the request is rejected and the OnQuotaExceeded event fires.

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

```pascal
    sgcWSRateLimiter1.Quotas.Enabled := True;

    with sgcWSRateLimiter1.Quotas.Quotas.Add as TsgcRateLimitQuotaItem do
    begin
      Name := 'free-tier-monthly';
      Scope := qscPerKey;
      Period := qpMonth;
      Limit := 10000;
    end;
```

```cpp
    sgcWSRateLimiter1->Quotas->Enabled = true;

    TsgcRateLimitQuotaItem *quota = (TsgcRateLimitQuotaItem*)
      sgcWSRateLimiter1->Quotas->Quotas->Add();
    quota->Name = "free-tier-monthly";
    quota->Scope = qscPerKey;
    quota->Period = qpMonth;
    quota->Limit = 10000;
```

**BurstProtection**

**What it does:** A short-timescale spike detector that runs in parallel with the main strategy. If more than *BurstThreshold* requests arrive from the same key within *BurstWindowMs* milliseconds, the key is placed in a cooldown for *CooldownSec* seconds during which every request is rejected — even if the main strategy would have allowed them.

**When to use it:** Detect scraper and scanner clients that flood a server with 100+ requests in 100 ms bursts but stay under a per-minute limit. Burst protection catches this machine-gun pattern that a human user never produces.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the burst detector. |
| BurstThreshold | Integer | 50 | Number of requests within BurstWindowMs that triggers a cooldown. |
| BurstWindowMs | Integer | 500 | Burst observation window in milliseconds. |
| CooldownSec | Integer | 30 | Duration of the cooldown period after a burst is detected. During cooldown every request is rejected. |

```pascal
    // More than 50 requests in 500ms triggers a 30-second cooldown
    sgcWSRateLimiter1.BurstProtection.Enabled := True;
    sgcWSRateLimiter1.BurstProtection.BurstThreshold := 50;
    sgcWSRateLimiter1.BurstProtection.BurstWindowMs := 500;
    sgcWSRateLimiter1.BurstProtection.CooldownSec := 30;
```

```cpp
    // More than 50 requests in 500ms triggers a 30-second cooldown
    sgcWSRateLimiter1->BurstProtection->Enabled = true;
    sgcWSRateLimiter1->BurstProtection->BurstThreshold = 50;
    sgcWSRateLimiter1->BurstProtection->BurstWindowMs = 500;
    sgcWSRateLimiter1->BurstProtection->CooldownSec = 30;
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

```pascal
    sgcWSRateLimiter1.Response.StatusCode := 429;
    sgcWSRateLimiter1.Response.Message := 'Too Many Requests — please slow down';
    sgcWSRateLimiter1.Response.RetryAfterHeader := True;
    sgcWSRateLimiter1.Response.IncludeRateLimitHeaders := True;
```

```cpp
    sgcWSRateLimiter1->Response->StatusCode = 429;
    sgcWSRateLimiter1->Response->Message = "Too Many Requests — please slow down";
    sgcWSRateLimiter1->Response->RetryAfterHeader = true;
    sgcWSRateLimiter1->Response->IncludeRateLimitHeaders = true;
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

```pascal
    // Poll from a TTimer and update a dashboard
    procedure TForm1.StatsTimer(Sender: TObject);
    begin
      LabelRequests.Caption := Format('Requests: %d', [sgcWSRateLimiter1.Stats.TotalRequests]);
      LabelThrottled.Caption := Format('Throttled: %d', [sgcWSRateLimiter1.Stats.TotalThrottled]);
      LabelActiveKeys.Caption := Format('Active keys: %d', [sgcWSRateLimiter1.Stats.ActiveKeys]);
      LabelUptime.Caption := Format('Uptime: %d s', [sgcWSRateLimiter1.Stats.Uptime]);
    end;
```

```cpp
    // Poll from a TTimer and update a dashboard
    void __fastcall TForm1::StatsTimer(TObject *Sender)
    {
      LabelRequests->Caption = "Requests: " + IntToStr(sgcWSRateLimiter1->Stats->TotalRequests);
      LabelThrottled->Caption = "Throttled: " + IntToStr(sgcWSRateLimiter1->Stats->TotalThrottled);
      LabelActiveKeys->Caption = "Active keys: " + IntToStr(sgcWSRateLimiter1->Stats->ActiveKeys);
      LabelUptime->Caption = "Uptime: " + IntToStr(sgcWSRateLimiter1->Stats->Uptime) + " s";
    }
```

**Events**

**OnThrottled:** Fired when a request is rejected by the strategy or burst protection. Provides the key (IP, API key or user) and the reason string ("token_bucket", "sliding_window", "fixed_window", "burst", "connection_rate" or "message_rate"). The *Allow* parameter (var Boolean) lets you override the decision and let the request through anyway.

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

```pascal
    // Enable rate limiter
    sgcWSRateLimiter1.Enabled := True;

    // Global Token Bucket: 50 burst, 10/sec sustained
    sgcWSRateLimiter1.TokenBucket.Enabled := True;
    sgcWSRateLimiter1.TokenBucket.Capacity := 50;
    sgcWSRateLimiter1.TokenBucket.RefillRate := 10;
    sgcWSRateLimiter1.TokenBucket.RefillIntervalMs := 1000;

    // Per-IP sliding window: 60 requests per minute per IP
    sgcWSRateLimiter1.PerIP.Enabled := True;
    sgcWSRateLimiter1.PerIP.Strategy := rlsSliding;
    sgcWSRateLimiter1.PerIP.MaxRequests := 60;
    sgcWSRateLimiter1.PerIP.WindowSec := 60;

    // Per-endpoint: expensive report endpoint = 10 req/min
    sgcWSRateLimiter1.PerEndpoint.Enabled := True;
    with sgcWSRateLimiter1.PerEndpoint.Rules.Add as TsgcRateLimitRuleItem do
    begin
      Name := 'expensive-report';
      Pattern := '*/api/v1/expensive-report*';
      Strategy := rlsSliding;
      MaxRequests := 10;
      WindowSec := 60;
    end;

    // Burst protection: 50 requests in 500ms triggers 30s cooldown
    sgcWSRateLimiter1.BurstProtection.Enabled := True;
    sgcWSRateLimiter1.BurstProtection.BurstThreshold := 50;
    sgcWSRateLimiter1.BurstProtection.BurstWindowMs := 500;
    sgcWSRateLimiter1.BurstProtection.CooldownSec := 30;

    // Monthly quota per API key: 10000 requests/month
    sgcWSRateLimiter1.Quotas.Enabled := True;
    with sgcWSRateLimiter1.Quotas.Quotas.Add as TsgcRateLimitQuotaItem do
    begin
      Name := 'free-tier-monthly';
      Scope := qscPerKey;
      Period := qpMonth;
      Limit := 10000;
    end;

    // HTTP 429 response with Retry-After and X-RateLimit-* headers
    sgcWSRateLimiter1.Response.StatusCode := 429;
    sgcWSRateLimiter1.Response.Message := 'Too Many Requests';
    sgcWSRateLimiter1.Response.RetryAfterHeader := True;
    sgcWSRateLimiter1.Response.IncludeRateLimitHeaders := True;

    // Persist state across restarts
    sgcWSRateLimiter1.StorageFile := 'ratelimit.dat';
    sgcWSRateLimiter1.LoadStateFromFile('ratelimit.dat');

    // Assign to server
    sgcWebSocketHTTPServer1.RateLimiter := sgcWSRateLimiter1;

    // Handle throttled events
    procedure TForm1.RateLimiterThrottled(Sender: TObject;
      const aKey, aReason: string; var Allow: Boolean);
    begin
      Log('Throttled ' + aKey + ': ' + aReason);
    end;

    // Handle quota exhausted events
    procedure TForm1.RateLimiterQuotaExceeded(Sender: TObject;
      const aKey, aQuotaName: string);
    begin
      Log('Quota ' + aQuotaName + ' exceeded for ' + aKey);
    end;
```

```cpp
    // Enable rate limiter
    sgcWSRateLimiter1->Enabled = true;

    // Global Token Bucket: 50 burst, 10/sec sustained
    sgcWSRateLimiter1->TokenBucket->Enabled = true;
    sgcWSRateLimiter1->TokenBucket->Capacity = 50;
    sgcWSRateLimiter1->TokenBucket->RefillRate = 10;
    sgcWSRateLimiter1->TokenBucket->RefillIntervalMs = 1000;

    // Per-IP sliding window: 60 requests per minute per IP
    sgcWSRateLimiter1->PerIP->Enabled = true;
    sgcWSRateLimiter1->PerIP->Strategy = rlsSliding;
    sgcWSRateLimiter1->PerIP->MaxRequests = 60;
    sgcWSRateLimiter1->PerIP->WindowSec = 60;

    // Per-endpoint: expensive report endpoint = 10 req/min
    sgcWSRateLimiter1->PerEndpoint->Enabled = true;
    TsgcRateLimitRuleItem *rule = (TsgcRateLimitRuleItem*)
      sgcWSRateLimiter1->PerEndpoint->Rules->Add();
    rule->Name = "expensive-report";
    rule->Pattern = "*/api/v1/expensive-report*";
    rule->Strategy = rlsSliding;
    rule->MaxRequests = 10;
    rule->WindowSec = 60;

    // Burst protection: 50 requests in 500ms triggers 30s cooldown
    sgcWSRateLimiter1->BurstProtection->Enabled = true;
    sgcWSRateLimiter1->BurstProtection->BurstThreshold = 50;
    sgcWSRateLimiter1->BurstProtection->BurstWindowMs = 500;
    sgcWSRateLimiter1->BurstProtection->CooldownSec = 30;

    // Monthly quota per API key: 10000 requests/month
    sgcWSRateLimiter1->Quotas->Enabled = true;
    TsgcRateLimitQuotaItem *quota = (TsgcRateLimitQuotaItem*)
      sgcWSRateLimiter1->Quotas->Quotas->Add();
    quota->Name = "free-tier-monthly";
    quota->Scope = qscPerKey;
    quota->Period = qpMonth;
    quota->Limit = 10000;

    // HTTP 429 response with Retry-After and X-RateLimit-* headers
    sgcWSRateLimiter1->Response->StatusCode = 429;
    sgcWSRateLimiter1->Response->Message = "Too Many Requests";
    sgcWSRateLimiter1->Response->RetryAfterHeader = true;
    sgcWSRateLimiter1->Response->IncludeRateLimitHeaders = true;

    // Persist state across restarts
    sgcWSRateLimiter1->StorageFile = "ratelimit.dat";
    sgcWSRateLimiter1->LoadStateFromFile("ratelimit.dat");

    // Assign to server
    sgcWebSocketHTTPServer1->RateLimiter = sgcWSRateLimiter1;

    // Handle throttled events
    void __fastcall TForm1::RateLimiterThrottled(TObject *Sender,
      const String aKey, const String aReason, bool &Allow)
    {
      Log("Throttled " + aKey + ": " + aReason);
    }

    // Handle quota exhausted events
    void __fastcall TForm1::RateLimiterQuotaExceeded(TObject *Sender,
      const String aKey, const String aQuotaName)
    {
      Log("Quota " + aQuotaName + " exceeded for " + aKey);
    }
```

**Thread Safety**

The rate limiter is fully thread-safe. All public methods use internal critical sections and thread-safe counters to protect concurrent access. The component can be shared by multiple server instances and accessed from any thread (server event handlers, timer threads, background workers) without external synchronization.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master switch that turns the entire rate limiter on or off. |
| `StorageFile: string` | `string` | `__property UnicodeString StorageFile;` | Optional file path used by the state-persistence methods. |
| `TokenBucket: TsgcRateLimitTokenBucket` | [TsgcRateLimitTokenBucket](../types/TsgcRateLimitTokenBucket.md) | `__property TsgcRateLimitTokenBucket * TokenBucket;` | Token Bucket algorithm configuration: capacity plus refill rate for smooth bursts. |
| `SlidingWindow: TsgcRateLimitSlidingWindow` | [TsgcRateLimitSlidingWindow](../types/TsgcRateLimitSlidingWindow.md) | `__property TsgcRateLimitSlidingWindow * SlidingWindow;` | Sliding Window algorithm configuration: MaxRequests over a rolling WindowSec. |
| `FixedWindow: TsgcRateLimitFixedWindow` | [TsgcRateLimitFixedWindow](../types/TsgcRateLimitFixedWindow.md) | `__property TsgcRateLimitFixedWindow * FixedWindow;` | Fixed Window algorithm configuration: MaxRequests inside a clock-aligned WindowSec. |
| `PerIP: TsgcRateLimitRule` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | `__property TsgcRateLimitRule * PerIP;` | Rate-limit rule scoped to the source IP address. |
| `PerAPIKey: TsgcRateLimitRule` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | `__property TsgcRateLimitRule * PerAPIKey;` | Rate-limit rule scoped to an API-key identifier (keys prefixed `apikey:`). |
| `PerUser: TsgcRateLimitRule` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) | `__property TsgcRateLimitRule * PerUser;` | Rate-limit rule scoped to a user identifier (keys prefixed `user:`). |
| `PerEndpoint: TsgcRateLimitRuleList` | [TsgcRateLimitRuleList](../types/TsgcRateLimitRuleList.md) | `__property TsgcRateLimitRuleList * PerEndpoint;` | Collection of pattern-based rules matched by wildcard against the request key. |
| `Quotas: TsgcRateLimitQuotaList` | [TsgcRateLimitQuotaList](../types/TsgcRateLimitQuotaList.md) | `__property TsgcRateLimitQuotaList * Quotas;` | Long-term caps (hour/day/month) evaluated on top of the main strategy. |
| `BurstProtection: TsgcRateLimitBurst` | [TsgcRateLimitBurst](../types/TsgcRateLimitBurst.md) | `__property TsgcRateLimitBurst * BurstProtection;` | Short-timescale spike detector that puts abusive keys into a cooldown. |
| `Response: TsgcRateLimitResponse` | [TsgcRateLimitResponse](../types/TsgcRateLimitResponse.md) | `__property TsgcRateLimitResponse * Response;` | Shape of the HTTP response returned for throttled requests (status, body, headers). |
| `Stats: TsgcRateLimitStats (read-only)` | [TsgcRateLimitStats](../types/TsgcRateLimitStats.md) | `__property TsgcRateLimitStats * Stats /* read-only */;` | Read-only counters with live statistics about evaluated and throttled requests. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnThrottled: TsgcRateLimitOnThrottled` | [TsgcRateLimitOnThrottled](../types/TsgcRateLimitOnThrottled.md) | `__property TsgcRateLimitOnThrottled OnThrottled;` | Fired when a request is rejected by the strategy or burst protection. |
| `OnQuotaExceeded: TsgcRateLimitOnQuotaExceeded` | [TsgcRateLimitOnQuotaExceeded](../types/TsgcRateLimitOnQuotaExceeded.md) | `__property TsgcRateLimitOnQuotaExceeded OnQuotaExceeded;` | Fired when a long-term quota is reached for a key. |
| `OnStateChange: TsgcRateLimitOnStateChange` | [TsgcRateLimitOnStateChange](../types/TsgcRateLimitOnStateChange.md) | `__property TsgcRateLimitOnStateChange OnStateChange;` | Fired when the Token Bucket size changes for a key. |

## Methods

Delphi

```pascal
function IsAllowed(const aKey: string; aCost: Integer = 1): Boolean;
function Consume(const aKey: string; aCost: Integer = 1): TsgcRateLimitResult;
procedure Reset(const aKey: string);
procedure ResetAll;
function GetRemaining(const aKey: string): Integer;
function GetRetryAfter(const aKey: string): Integer;
procedure SaveStateToFile(const aFileName: string);
procedure LoadStateFromFile(const aFileName: string);
procedure SaveStateToStream(aStream: TStream);
procedure LoadStateFromStream(aStream: TStream);
function IsConnectionAllowed(const aIP: string): Boolean;
function IsMessageAllowed(const aIP: string; const aMessage: string = ''): Boolean;
procedure RegisterConnection(const aIP: string);
procedure UnregisterConnection(const aIP: string);
```

C++Builder

```cpp
bool __fastcall IsAllowed(const UnicodeString aKey, int aCost = 1);
TsgcRateLimitResult __fastcall Consume(const UnicodeString aKey, int aCost = 1);
void __fastcall Reset(const UnicodeString aKey);
void __fastcall ResetAll();
int __fastcall GetRemaining(const UnicodeString aKey);
int __fastcall GetRetryAfter(const UnicodeString aKey);
void __fastcall SaveStateToFile(const UnicodeString aFileName);
void __fastcall LoadStateFromFile(const UnicodeString aFileName);
void __fastcall SaveStateToStream(TStream * aStream);
void __fastcall LoadStateFromStream(TStream * aStream);
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage = '');
void __fastcall RegisterConnection(const UnicodeString aIP);
void __fastcall UnregisterConnection(const UnicodeString aIP);
```

| Methods | Description |
| --- | --- |
| `IsAllowed` | Returns True if a request of the given cost is allowed for the specified key. |
| `Consume` | Consumes cost tokens and returns a detailed TsgcRateLimitResult. |
| `Reset` | Clears the counters for a single key. |
| `ResetAll` | Clears every internal counter and resets the Stats object. |
| `SaveStateToFile` | Persists all buckets and counters to the given file. |
| `LoadStateFromFile` | Restores buckets and counters previously saved to a file. |
| `SaveStateToStream` | Persists the internal state to an arbitrary TStream. |
| `LoadStateFromStream` | Restores the internal state from an arbitrary TStream. |
| `IsConnectionAllowed` | Server hook: returns True if a new connection from IP passes rate limiting. |
| `IsMessageAllowed` | Server hook: returns True if a message from IP passes rate limiting. |
| `RegisterConnection` | Registers a new connection for tracking (called automatically by the server). |
| `UnregisterConnection` | Removes a connection from tracking (called automatically on disconnect). |

## Method details

### IsAllowed

Returns True if a request of the given cost is allowed for the specified key.

```pascal
function IsAllowed(const aKey: string; aCost: Integer = 1): Boolean;
```

```cpp
bool __fastcall IsAllowed(const UnicodeString aKey, int aCost = 1);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Rate-limit key to evaluate (for example an IP address, `apikey:XXX` or `user:alice@example.com`). Matching against PerEndpoint/PerAPIKey/PerUser/PerIP is based on this value. |
| `aCost` | `Integer` | Number of tokens (or window slots) the request should consume. Defaults to 1. Use a higher cost for expensive operations so a single call counts as several against the budget. |

**Returns:** Returns True if the request would be allowed, False if it would be throttled. (`Boolean`)

**Remarks**

Equivalent to calling Consume(aKey, aCost) and inspecting only the `Allowed` field of the result — but IsAllowed also updates the counters and fires OnThrottled when the request is rejected. Returns True immediately when Enabled is False. Call this from custom request handlers where you do not need the RetryAfterSec / Remaining / Reason fields that Consume returns.

**Example**

```pascal
if not sgcWSRateLimiter1.IsAllowed('apikey:' + ApiKey) then
  raise Exception.Create('Too many requests');
// proceed with expensive operation
```

### Consume

Consumes cost tokens and returns a detailed TsgcRateLimitResult.

```pascal
function Consume(const aKey: string; aCost: Integer = 1): TsgcRateLimitResult;
```

```cpp
TsgcRateLimitResult __fastcall Consume(const UnicodeString aKey, int aCost = 1);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Rate-limit key to evaluate (IP, `apikey:XXX`, `user:...` or an endpoint path). Used by ResolveRule to pick PerEndpoint / PerAPIKey / PerUser / PerIP, and otherwise falls back to the global strategy. |
| `aCost` | `Integer` | Number of tokens (or slots) to consume from the budget. Defaults to 1. Use a higher value for expensive operations so a single call counts as several requests. |

**Returns:** A `TsgcRateLimitResult` record with `Allowed` (Boolean), `Remaining` (tokens/slots left), `RetryAfterSec` (seconds the caller should wait) and `Reason` ("token_bucket", "sliding_window", "fixed_window", "burst", "quota:Name" or "" when allowed). (`TsgcRateLimitResult`)

**Remarks**

The core allowance-check primitive. Evaluates, in order, burst protection, the scoped rule (PerEndpoint -> PerAPIKey -> PerUser -> PerIP) or global strategy (TokenBucket -> SlidingWindow -> FixedWindow), then quotas. Updates internal counters, increments Stats, and fires OnThrottled (with an `Allow` var parameter that lets the handler overturn a rejection) or OnQuotaExceeded. Use the returned `RetryAfterSec` to populate the HTTP `Retry-After` header.

**Example**

```pascal
var
  oResult: TsgcRateLimitResult;
begin
  oResult := sgcWSRateLimiter1.Consume('apikey:' + ApiKey);
  if not oResult.Allowed then
  begin
    Response.StatusCode := 429;
    Response.CustomHeaders.Values['Retry-After'] := IntToStr(oResult.RetryAfterSec);
    Response.ContentText := 'Throttled: ' + oResult.Reason;
    Exit;
  end;
end;
```

### Reset

Clears the counters for a single key.

```pascal
procedure Reset(const aKey: string);
```

```cpp
void __fastcall Reset(const UnicodeString aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `const string` | Rate-limit key whose counters should be cleared. Must exactly match the key previously used with IsAllowed / Consume. |

**Remarks**

Clears the Token Bucket, Sliding Window, Fixed Window, burst tracker and connection counter for just this key. The next call for `aKey` starts from a fresh state (full bucket, empty windows). Typical use is to forgive a client after manual review, to drop a stale entry from the internal tables, or inside an admin UI that exposes a "Reset" button per key. Quota counters are shared across keys by period and are not reset by this method — they only reset at the start of each calendar period.

**Example**

```pascal
// Forgive a client that has been manually reviewed
sgcWSRateLimiter1.Reset('apikey:' + ApiKey);
```

### ResetAll

Clears every internal counter and resets the Stats object.

```pascal
procedure ResetAll;
```

```cpp
void __fastcall ResetAll();
```

**Remarks**

Empties the Token Bucket table, Sliding Window table, Fixed Window table, quota counters, burst tracker and connection counter for every tracked key, and calls Stats.Reset so TotalRequests / TotalThrottled / TotalQuotaExceeded / ActiveKeys return to zero and Uptime restarts. Use at administrative reset points (after deploying a new configuration, on a nightly cron or after ingesting a persisted state from LoadStateFromFile that you want to discard).

**Example**

```pascal
// Clear everything after a config change
sgcWSRateLimiter1.ResetAll;
```

### SaveStateToFile

Persists all buckets and counters to the given file.

```pascal
procedure SaveStateToFile(const aFileName: string);
```

```cpp
void __fastcall SaveStateToFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Destination file path. The file is overwritten if it exists. Usually the same value as the StorageFile property. |

**Remarks**

Writes a binary snapshot of all Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters to the given file by creating a TFileStream and delegating to SaveStateToStream. Call this at graceful shutdown (and optionally from a periodic timer) so that counters survive a process restart — a rolling Token Bucket continues refilling from where it stopped instead of starting fresh and accepting a huge burst.

**Example**

```pascal
// Persist on shutdown so counters survive restarts
procedure TForm1.FormClose(Sender: TObject; var Action: TCloseAction);
begin
  sgcWSRateLimiter1.SaveStateToFile('ratelimit.dat');
end;
```

### LoadStateFromFile

Restores buckets and counters previously saved to a file.

```pascal
procedure LoadStateFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadStateFromFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Source file path, typically the same value used in a previous call to SaveStateToFile. The method returns silently if the file does not exist, so it is safe to call at startup before any state has ever been persisted. |

**Remarks**

Opens the file as a TFileStream and delegates to LoadStateFromStream, which clears all current state and rehydrates Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters from the snapshot. Call once at startup (typically after assigning StorageFile) so counters continue from where they left off at the previous shutdown.

**Example**

```pascal
// Rehydrate counters at startup
procedure TForm1.FormCreate(Sender: TObject);
begin
  sgcWSRateLimiter1.StorageFile := 'ratelimit.dat';
  sgcWSRateLimiter1.LoadStateFromFile(sgcWSRateLimiter1.StorageFile);
end;
```

### SaveStateToStream

Persists the internal state to an arbitrary TStream.

```pascal
procedure SaveStateToStream(aStream: TStream);
```

```cpp
void __fastcall SaveStateToStream(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Destination stream. Any TStream descendant is accepted — TFileStream for disk, TMemoryStream for in-memory snapshots, or a TStream wrapping a database BLOB / network socket for centralized state sharing. |

**Remarks**

Writes a binary snapshot of all Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters to the given stream. Format is internal; the produced bytes must be fed back to LoadStateFromStream of a compatible component version. The caller owns the stream and is responsible for creating and freeing it. Use this overload (instead of SaveStateToFile) to persist state to a shared database or to replicate state between nodes.

**Example**

```pascal
var
  oMemStream: TMemoryStream;
begin
  oMemStream := TMemoryStream.Create;
  try
    sgcWSRateLimiter1.SaveStateToStream(oMemStream);
    oMemStream.Position := 0;
    UploadToSharedStorage(oMemStream);
  finally
    oMemStream.Free;
  end;
end;
```

### LoadStateFromStream

Restores the internal state from an arbitrary TStream.

```pascal
procedure LoadStateFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadStateFromStream(TStream * aStream);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aStream` | `TStream` | Source stream positioned at the first byte produced by a previous SaveStateToStream call. Any TStream descendant is accepted. |

**Remarks**

Clears all current state and rehydrates Token Bucket sizes, Sliding Window timestamps, Fixed Window counters, burst tracker state and quota counters from the stream. Use this overload (instead of LoadStateFromFile) when the saved state lives in a database BLOB, in shared storage or in memory. The caller owns the stream and is responsible for positioning it before the call and freeing it afterwards.

**Example**

```pascal
var
  oMemStream: TMemoryStream;
begin
  oMemStream := DownloadFromSharedStorage;
  try
    oMemStream.Position := 0;
    sgcWSRateLimiter1.LoadStateFromStream(oMemStream);
  finally
    oMemStream.Free;
  end;
end;
```

### IsConnectionAllowed

Server hook: returns True if a new connection from IP passes rate limiting.

```pascal
function IsConnectionAllowed(const aIP: string): Boolean;
```

```cpp
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IP address of the incoming connection. Typically the client's peer IP as seen by the server (or the X-Forwarded-For value when a proxy is in front). |

**Returns:** Returns True if the connection should be accepted, False if it should be rejected with HTTP 429. (`Boolean`)

**Remarks**

Server-integration helper invoked automatically on every new incoming connection when the rate limiter is assigned to a server's `RateLimiter` property. Internally evaluates PerIP, burst protection and the global strategy and increments connection-level counters. Returns True immediately when Enabled is False. You rarely call this directly — use it only from custom transport code that is not covered by the built-in server integration.

**Example**

```pascal
// Manual gate in a custom OnConnect handler
procedure TForm1.ServerConnect(Connection: TsgcWSConnection);
begin
  if not sgcWSRateLimiter1.IsConnectionAllowed(Connection.PeerIP) then
    Connection.Disconnect;
end;
```

### IsMessageAllowed

Server hook: returns True if a message from IP passes rate limiting.

```pascal
function IsMessageAllowed(const aIP: string; const aMessage: string = ''): Boolean;
```

```cpp
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IP address of the client sending the message. Used as the key for PerIP and burst protection. |
| `aMessage` | `const string` | Optional message payload or endpoint path. Passed to the PerEndpoint wildcard matcher so per-endpoint rules can see the URL / command being invoked. Defaults to an empty string. |

**Returns:** Returns True if the message should be processed, False if it should be rejected. (`Boolean`)

**Remarks**

Server-integration helper invoked automatically on every received message when the rate limiter is assigned to a server's `RateLimiter` property. Evaluates PerIP, PerEndpoint, PerAPIKey, PerUser, quotas and burst protection. Returns True immediately when Enabled is False. Use directly only from custom protocol code that is not covered by the built-in server integration.

**Example**

```pascal
// Manual gate inside a custom OnMessage handler
procedure TForm1.ServerMessage(Connection: TsgcWSConnection; const Text: string);
begin
  if not sgcWSRateLimiter1.IsMessageAllowed(Connection.PeerIP, Text) then
  begin
    Connection.WriteData('Rate limited');
    Exit;
  end;
  ProcessCommand(Connection, Text);
end;
```

### RegisterConnection

Registers a new connection for tracking (called automatically by the server).

```pascal
procedure RegisterConnection(const aIP: string);
```

```cpp
void __fastcall RegisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IP address of the client whose connection is being registered. Used as the tracking key inside the internal connection table. |

**Remarks**

Adds the IP to the internal connection-tracking table and increments the `ActiveKeys` counter exposed through Stats. When the rate limiter is assigned to a server's `RateLimiter` property this is called automatically after IsConnectionAllowed returns True. Call it manually only from custom transport code where the built-in integration is not available. Always pair each RegisterConnection with a matching UnregisterConnection on disconnect to avoid stale counters.

**Example**

```pascal
procedure TForm1.ServerConnect(Connection: TsgcWSConnection);
begin
  sgcWSRateLimiter1.RegisterConnection(Connection.PeerIP);
end;
```

### UnregisterConnection

Removes a connection from tracking (called automatically on disconnect).

```pascal
procedure UnregisterConnection(const aIP: string);
```

```cpp
void __fastcall UnregisterConnection(const UnicodeString aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `const string` | IP address of the client whose connection is being removed from tracking. Must match the value passed to the matching RegisterConnection call. |

**Remarks**

Removes the IP from the internal connection-tracking table and decrements the `ActiveKeys` counter exposed through Stats. Called automatically on disconnect by the built-in server integration. Call it manually only from custom transport code that registered the connection itself — failing to unregister eventually produces a stale `ActiveKeys` value and may trip the connection-rate limits even though no client is actually connected.

**Example**

```pascal
procedure TForm1.ServerDisconnect(Connection: TsgcWSConnection);
begin
  sgcWSRateLimiter1.UnregisterConnection(Connection.PeerIP);
end;
```


# TsgcWSCircuitBreaker

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_CircuitBreaker

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSCircuitBreaker implements the Circuit Breaker resilience pattern for client-side calls to HTTP APIs.

TsgcWSCircuitBreaker implements the Circuit Breaker resilience pattern for client-side calls to HTTP APIs. It prevents cascading failures when a remote endpoint becomes unavailable by tracking failures in a rolling window, opening the circuit once configurable thresholds are reached, and rejecting calls immediately during the cooldown period. It supports failure-count and failure-rate thresholds, slow-call detection, half-open trial calls, exception classification (record / ignore), per-endpoint overrides, fallback responses, and real-time metrics.

The circuit breaker integrates automatically with any descendant of **TsgcHTTPAPI_client** (OpenAI, Anthropic, Gemini, Grok, DeepSeek, Mistral, Ollama, Stripe, Binance, Bybit, Coinbase, Kraken and the other API wrappers) through the **CircuitBreaker** property. Once assigned, every Get / Post / Put / Patch / Delete call is wrapped automatically. One independent circuit is maintained per unique hostname.

**Quick Start**

**1.** Drop a **TsgcWSCircuitBreaker** component on the form.

**2.** Configure Thresholds (when to open) and Recovery (how to recover):

sgcWSCircuitBreaker1.Thresholds.FailureCount := 5; sgcWSCircuitBreaker1.Recovery.CooldownSec := 30;

**3.** Assign the circuit breaker to an HTTP API client (any TsgcHTTPAPI_client descendant):

sgcAI_OpenAI1.CircuitBreaker := sgcWSCircuitBreaker1;

**4.** Call Get / Post / Delete / Patch / Put on the client. The breaker records successes and failures automatically and rejects new calls while the circuit is Open.

**States**

**What it does:** The circuit breaker is a three-state machine. Each host (key) has its own independent state that controls whether outbound calls are allowed, rejected, or sent as trials.

| **State** | **Behavior** | **Transition** |
| --- | --- | --- |
| csClosed | All calls pass through. Failures are counted in the rolling window. | Moves to csOpen when FailureCount, FailureRatePercent or SlowCallRatePercent is reached. |
| csOpen | Every call is rejected immediately. OnCallRejected fires for each attempt. | Moves to csHalfOpen after Recovery.CooldownSec seconds elapsed since opening. |
| csHalfOpen | Up to Recovery.HalfOpenTrialCalls trial calls are allowed to probe recovery. | Moves to csClosed when the trials succeed; moves back to csOpen if any trial fails. |

**Top-level Properties**

**What it does:** Master switch for the component plus the two key names used when no per-call key is supplied. The client-side integration uses the target hostname as the key automatically — DefaultKey and ServerKey only apply to manual Execute/RecordSuccess/RecordFailure calls and to the optional server-integration helpers.

**When to use it:** Disable the breaker at runtime during a controlled load test or during a maintenance window without unassigning it from the HTTP client. Set a meaningful DefaultKey (for example `'openai-api'`) when you drive Execute manually inside custom code.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Master switch. When False, every public method short-circuits to "allowed" and no counters are updated. |
| DefaultKey | string | ‘default’ | Key used by the parameterless overloads of Execute, RecordSuccess and RecordFailure. |
| ServerKey | string | ‘server’ | Key used by the optional server-integration hooks (IsConnectionAllowed, IsMessageAllowed, RecordMessageError). |

```csharp
    circuitBreaker.Enabled = true;
    circuitBreaker.DefaultKey = "openai-api";
    circuitBreaker.ServerKey = "server";
```

**Thresholds**

**What it does:** Defines the conditions that move the circuit from Closed to Open. The breaker opens when FailureCount raw failures are reached, or when FailureRatePercent of calls in the window fail (after MinCalls), or when SlowCallRatePercent of calls exceed SlowCallDurationMs.

**When to use it:** Your server calls OpenAI's API. When 5 failures occur within 60 seconds (or 50% of calls fail once at least 10 calls have been observed), open the circuit and stop hammering OpenAI — let the remote recover instead of piling on retries.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | True | Enables threshold-based opening. When False the circuit never opens automatically. |
| FailureCount | Integer | 5 | Absolute number of failures in the rolling window that trips the breaker. |
| FailureRatePercent | Integer | 50 | Failure percentage (0-100) that trips the breaker once MinCalls is reached. |
| SlowCallDurationMs | Integer | 3000 | Threshold (ms) above which a successful call is also counted as "slow". |
| SlowCallRatePercent | Integer | 0 | Percentage (0-100) of slow calls that trips the breaker. 0 disables slow-call detection. |
| MinCalls | Integer | 10 | Minimum calls observed before rate thresholds are evaluated (avoids tripping on small samples). |

```csharp
    // Open after 5 failures, or 50% failure rate on at least 10 calls
    circuitBreaker.Thresholds.Enabled = true;
    circuitBreaker.Thresholds.FailureCount = 5;
    circuitBreaker.Thresholds.FailureRatePercent = 50;
    circuitBreaker.Thresholds.MinCalls = 10;
    // Also treat any call slower than 3 seconds as a "slow" call
    circuitBreaker.Thresholds.SlowCallDurationMs = 3000;
    circuitBreaker.Thresholds.SlowCallRatePercent = 60;
```

**TimeWindow**

**What it does:** Defines the rolling-window used for the threshold evaluation. The window is divided into BucketCount sub-buckets so old counters age out smoothly as time advances. Thresholds are always evaluated against the sum of live buckets.

**When to use it:** Use a 30-second rolling window with 6 buckets so transient spikes don't trip the circuit but sustained failure does. Longer windows smooth noise; shorter windows react faster to outages. More buckets give smoother aging but consume slightly more memory per host.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| RollingWindowSec | Integer | 60 | Total width of the rolling window in seconds. Older samples are discarded. |
| BucketCount | Integer | 10 | Number of sub-buckets the window is divided into. Each bucket holds success / failure / slow counters. |

```csharp
    // 30-second window split into 6 buckets (5 seconds each)
    circuitBreaker.TimeWindow.RollingWindowSec = 30;
    circuitBreaker.TimeWindow.BucketCount = 6;
```

**Recovery**

**What it does:** Controls how the circuit recovers from the Open state. After CooldownSec elapsed, the breaker transitions to HalfOpen and allows HalfOpenTrialCalls probe calls through. If the trials succeed the breaker closes; if they fail it re-opens and the cooldown timer restarts.

**When to use it:** After opening, wait 30 seconds then let one trial call through to test recovery before re-closing. A longer cooldown protects a struggling upstream from another wave of traffic; a short cooldown reopens quickly for services that only flicker.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| CooldownSec | Integer | 30 | Seconds to wait in the Open state before transitioning to HalfOpen. |
| HalfOpenTrialCalls | Integer | 1 | Number of trial calls permitted in HalfOpen before deciding to close or re-open. |
| AutoReset | Boolean | True | When True, counters are cleared automatically on state transitions. |
| MaxRetries | Integer | 3 | Informational ceiling consumed by retry helpers. No automatic retrying is done by the breaker itself. |

```csharp
    // After opening: wait 30s, then allow 1 trial call, then decide
    circuitBreaker.Recovery.CooldownSec = 30;
    circuitBreaker.Recovery.HalfOpenTrialCalls = 1;
    circuitBreaker.Recovery.AutoReset = true;
    circuitBreaker.Recovery.MaxRetries = 3;
```

**Fallback**

**What it does:** Configures an alternative payload served while the circuit is Open. When Fallback.Enabled is True and Execute / ExecuteWithResult rejects a call, the OnFallback event fires with a response initialized from CachedResponse (or CustomMessage). Handlers may replace this string before it is returned to the caller.

**When to use it:** Return a cached last-known-good response when OpenAI is down so users see degraded-but-functional behavior (for example the previously generated summary) instead of an error. Use CustomMessage for a static "maintenance mode" JSON body.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the fallback path. When False, rejected calls just return without firing OnFallback. |
| CachedResponse | string | ‘’ | Static payload returned while the circuit is Open. Takes precedence over CustomMessage. |
| CustomMessage | string | ‘’ | Fallback payload used when CachedResponse is empty. |
| UseLastSuccess | Boolean | False | When True, the last successful response observed for the key is served as the fallback. |

```csharp
    // When api.openai.com is down, serve a safe JSON body instead of erroring
    circuitBreaker.Fallback.Enabled = true;
    circuitBreaker.Fallback.CachedResponse =
      "{\"error\":\"service unavailable\",\"retry_after\":30}";
    circuitBreaker.Fallback.CustomMessage =
      "{\"error\":\"ai service temporarily offline\"}";
    circuitBreaker.Fallback.UseLastSuccess = true;
```

**Classification**

**What it does:** Classifies raised exceptions as either "recorded as failure" or "ignored". Only recorded exceptions advance the failure counters. MatchMode selects how the strings in RecordAsFailure / IgnoreExceptions are compared to the exception text (`ClassName: Message`).

**When to use it:** Treat `EIdHTTPProtocolException` with 500/502/503/504 as failures, but ignore `EIdHTTPProtocolException` 400/401/404 (business errors should not trip the circuit). Leaving RecordAsFailure empty means every non-ignored exception is recorded.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| RecordAsFailure | TStringList | empty | Patterns matched against exception text; matching exceptions count as failures. Empty list = record everything not ignored. |
| IgnoreExceptions | TStringList | empty | Patterns matched against exception text; matching exceptions are dropped (neither success nor failure). |
| MatchMode | TsgcCircuitBreakerExceptionMatch | cemContains | Comparison mode: cemExact, cemContains, cemStartsWith or cemWildcard (`*` / `?`). |

```csharp
    // Record HTTP 5xx and timeouts as failures; ignore client-side 4xx
    circuitBreaker.Classification.MatchMode = ExceptionMatch.Contains;
    circuitBreaker.Classification.RecordAsFailure.Add("HTTP/1.1 500");
    circuitBreaker.Classification.RecordAsFailure.Add("HTTP/1.1 502");
    circuitBreaker.Classification.RecordAsFailure.Add("HTTP/1.1 503");
    circuitBreaker.Classification.RecordAsFailure.Add("HTTP/1.1 504");
    circuitBreaker.Classification.RecordAsFailure.Add("timeout");
    circuitBreaker.Classification.IgnoreExceptions.Add("HTTP/1.1 400");
    circuitBreaker.Classification.IgnoreExceptions.Add("HTTP/1.1 401");
    circuitBreaker.Classification.IgnoreExceptions.Add("HTTP/1.1 404");
```

**PerEndpoint**

**What it does:** Collection of pattern-based overrides. Each TsgcCircuitBreakerEndpointItem has its own Pattern (wildcards `*` and `?` supported), an OverrideThresholds block and an OverrideRecovery block. When the active key (hostname) matches an enabled item, that item's settings replace the top-level Thresholds / Recovery for the duration of the call.

**When to use it:** Separate circuits per API: `api.openai.com` has lenient thresholds (it occasionally slows under load), but `api.stripe.com` is payment-critical and should open faster to fail closed. Add one endpoint item per host with tuned thresholds.

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Enabled | Boolean | False | Enables the endpoint-override collection. When False no items are evaluated. |
| Items | TCollection | empty | Collection of TsgcCircuitBreakerEndpointItem. First enabled match wins. |

Each **TsgcCircuitBreakerEndpointItem** exposes:

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Pattern | string | ‘’ | Wildcard pattern matched against the key (hostname). Supports `*` and `?`. |
| Enabled | Boolean | True | Disables this item without deleting it. |
| OverrideThresholds | TsgcCircuitBreakerThresholds | defaults | Thresholds applied when the pattern matches. Active only when its own Enabled is True. |
| OverrideRecovery | TsgcCircuitBreakerRecovery | defaults | Recovery settings applied when the pattern matches. |

```csharp
    circuitBreaker.PerEndpoint.Enabled = true;

    // OpenAI - lenient: 10 failures, 60s cooldown
    var openai = circuitBreaker.PerEndpoint.Items.Add();
    openai.Pattern = "api.openai.com";
    openai.Enabled = true;
    openai.OverrideThresholds.Enabled = true;
    openai.OverrideThresholds.FailureCount = 10;
    openai.OverrideThresholds.FailureRatePercent = 70;
    openai.OverrideRecovery.CooldownSec = 60;

    // Stripe - payment critical: open fast, recover slow
    var stripe = circuitBreaker.PerEndpoint.Items.Add();
    stripe.Pattern = "api.stripe.com";
    stripe.Enabled = true;
    stripe.OverrideThresholds.Enabled = true;
    stripe.OverrideThresholds.FailureCount = 3;
    stripe.OverrideThresholds.FailureRatePercent = 30;
    stripe.OverrideRecovery.CooldownSec = 120;
```

**Metrics**

**What it does:** Read-only counters updated atomically as calls flow through the breaker. Aggregated across all keys / hostnames. CurrentOpenBreakers is refreshed after every state transition; AverageLatencyMs is a running average of the durations observed by Execute.

**When to use it:** Live dashboard showing per-host circuit states, failure rates and rejected counts. Poll Metrics from a TTimer to paint gauges for operators, or emit them to Prometheus / StatsD for alerting.

| **Property** | **Type** | **Description** |
| --- | --- | --- |
| TotalCalls | Int64 | Total calls processed (successes + recorded failures). |
| TotalFailures | Int64 | Total failures recorded across all keys. |
| TotalSuccesses | Int64 | Total successful calls recorded across all keys. |
| TotalRejected | Int64 | Total calls rejected because the circuit was Open. |
| CurrentOpenBreakers | Integer | Number of keys currently in the Open state. |
| AverageLatencyMs | Double | Running average latency (ms) measured around Execute / ExecuteWithResult calls. |

```csharp
    // Poll from a Timer and update a dashboard
    private void MetricsTimer_Tick(object sender, EventArgs e)
    {
        labelCalls.Text = $"Calls: {circuitBreaker.Metrics.TotalCalls} " +
            $"(ok {circuitBreaker.Metrics.TotalSuccesses} / " +
            $"fail {circuitBreaker.Metrics.TotalFailures} / " +
            $"rejected {circuitBreaker.Metrics.TotalRejected})";
        labelOpen.Text = $"Open breakers: {circuitBreaker.Metrics.CurrentOpenBreakers}";
        labelLatency.Text = $"Avg latency: {circuitBreaker.Metrics.AverageLatencyMs:0.0} ms";
    }
```

**Events**

**OnStateChange:** Fired when a circuit transitions between states. Provides the key, the old state and the new state (csClosed, csOpen or csHalfOpen). Useful for logging, alerting and updating live UI.

**OnCallRejected:** Fired when a call is rejected because the circuit is Open or the HalfOpen trial budget is exhausted. Provides the key and a reason string (for example `Circuit Open`).

**OnFallback:** Fired just before a fallback response is returned. The aResponse parameter (var string) is initialized from Fallback.CachedResponse / CustomMessage and may be replaced by the handler.

**OnFailureRecorded:** Fired every time a failure is recorded. Provides the key and the exception text (`ClassName: Message`). Use for structured logging or to correlate with upstream incident tracking.

**OnSlowCall:** Fired when a successful call exceeded Thresholds.SlowCallDurationMs. Provides the key and the measured duration in milliseconds.

**Public Methods**

| **Method** | **Description** |
| --- | --- |
| Execute(Key, Action) | Runs the TProc under the given key. Checks IsCallAllowed first, records success / failure / slow automatically and returns True if the action executed. |
| Execute(Action) | Overload using DefaultKey. |
| ExecuteWithResult(Key, Action, out Result) | (D2009+) Runs a TFunc<TObject> and returns its result via the out parameter; same accounting as Execute. |
| RecordSuccess(Key) | Records a successful call. Advances HalfOpen -> Closed when trials succeed. |
| RecordSuccess | Overload using DefaultKey. |
| RecordFailure(Key, Exception) | Records a failure with optional exception text; triggers transition evaluation. |
| RecordFailure(Exception) | Overload using DefaultKey. |
| ForceOpen(Key) | Manually forces the circuit into the Open state. |
| ForceClose(Key) | Manually forces the circuit into the Closed state. |
| Reset(Key) | Clears counters and state for the given key. |
| ResetAll | Clears every tracked circuit and resets Metrics. |
| GetState(Key) | Returns the current TsgcCircuitState for the key. |
| IsCallAllowed(Key) | Returns True if a new call is currently allowed. Called automatically by the HTTP API client before every request. |
| GetFailureRate(Key) | Returns the current failure percentage (0.0 - 100.0) observed in the rolling window. |
| GetTotalCalls(Key) | Returns the number of calls observed in the rolling window for the key. |
| GetLastStateChange(Key) | Returns the TDateTime of the last state transition. |
| GetOpenBreakers | Returns TArray<string> of keys currently in the Open state. |
| SaveStateToFile(FileName) | Persists every circuit's state and counters to a file. |
| LoadStateFromFile(FileName) | Restores circuit states from a previously saved file. |
| IsConnectionAllowed(IP) | Server-side self-protection hook. Secondary to the primary client-side use. Returns True if the ServerKey circuit is not Open. |
| IsMessageAllowed(IP, Message) | Server-side self-protection hook. Returns True if the ServerKey circuit is not Open. |
| RegisterConnection(IP) | Server-side hook reserved for future per-IP metrics (currently no-op). |
| UnregisterConnection(IP) | Server-side hook reserved for future per-IP metrics (currently no-op). |
| RecordMessageError(IP, Exception) | Server-side self-protection hook. Records a failure on ServerKey. |
| RecordMessageSuccess(IP) | Server-side self-protection hook. Records a success on ServerKey. |

**Automatic Integration**

When assigned to a TsgcHTTPAPI_client descendant via the CircuitBreaker property, the client automatically:

- **Before every Get / Post / Put / Patch / Delete:** Derives the key from the target URL hostname (for example `api.openai.com`) and calls IsCallAllowed(host). If the circuit is Open the call is rejected with the exception "Circuit breaker open for <host> - call rejected" and OnCallRejected fires.
- **On successful HTTP response:** Calls RecordSuccess(host) to update counters, enabling HalfOpen trials to close the circuit when the remote recovers.
- **On exception:** Calls RecordFailure(host, exception.Message), applies Classification rules to decide whether to count or ignore, evaluates transitions, then re-raises the exception to the caller.
- **One circuit per host:** Calls to different hosts (for example `api.openai.com`, `api.anthropic.com`, `api.stripe.com`) track fully independent circuits.

**Complete Example**

```csharp
    // Enable the circuit breaker
    circuitBreaker.Enabled = true;

    // Thresholds: open after 5 failures, or 50% failure rate on 10+ calls
    circuitBreaker.Thresholds.Enabled = true;
    circuitBreaker.Thresholds.FailureCount = 5;
    circuitBreaker.Thresholds.FailureRatePercent = 50;
    circuitBreaker.Thresholds.SlowCallDurationMs = 3000;
    circuitBreaker.Thresholds.MinCalls = 10;

    // Rolling window: 60 seconds / 10 buckets
    circuitBreaker.TimeWindow.RollingWindowSec = 60;
    circuitBreaker.TimeWindow.BucketCount = 10;

    // Recovery: wait 30s in Open, then 1 trial call in HalfOpen
    circuitBreaker.Recovery.CooldownSec = 30;
    circuitBreaker.Recovery.HalfOpenTrialCalls = 1;

    // Classification: record HTTP 5xx and timeouts, ignore 4xx
    circuitBreaker.Classification.MatchMode = ExceptionMatch.Contains;
    circuitBreaker.Classification.RecordAsFailure.Add("HTTP/1.1 5");
    circuitBreaker.Classification.RecordAsFailure.Add("timeout");
    circuitBreaker.Classification.IgnoreExceptions.Add("HTTP/1.1 404");

    // Fallback: serve a cached payload while the circuit is Open
    circuitBreaker.Fallback.Enabled = true;
    circuitBreaker.Fallback.CustomMessage = "{\"error\":\"service unavailable\"}";

    // Per-endpoint overrides
    circuitBreaker.PerEndpoint.Enabled = true;
    var stripe = circuitBreaker.PerEndpoint.Items.Add();
    stripe.Pattern = "api.stripe.com";
    stripe.OverrideThresholds.Enabled = true;
    stripe.OverrideThresholds.FailureCount = 3;
    stripe.OverrideRecovery.CooldownSec = 120;

    // Persist circuit state across restarts
    circuitBreaker.LoadStateFromFile("circuit.dat");

    // Attach to an HTTP API client (any TsgcHTTPAPI_client descendant)
    client.CircuitBreaker = circuitBreaker;

    // Use the client normally; the breaker intercepts Get / Post / etc.
    try
    {
        string response = client.Get("https://api.openai.com/v1/models");
    }
    catch (Exception ex)
    {
        if (ex.Message.Contains("Circuit breaker open"))
            Log("Circuit open for api.openai.com - using fallback");
        else
            Log("Call failed: " + ex.Message);
    }

    // Handle state changes
    circuitBreaker.OnStateChange += (sender, e) =>
    {
        Log($"Circuit {e.Key}: {e.OldState} -> {e.NewState}");
    };

    // Handle fallback responses
    circuitBreaker.OnFallback += (sender, e) =>
    {
        Log("Fallback used for " + e.Key);
    };
```

**Thread Safety**

The circuit breaker is fully thread-safe. All public methods use internal critical sections and thread-safe lists to protect concurrent access to per-key state, the rolling window and the metrics counters. A single component can be shared by multiple HTTP API clients and accessed from any thread (event handlers, timers, background workers) without external synchronization.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcCircuitBreakerClassification Classification { get; }` | [TsgcCircuitBreakerClassification](../types/TsgcCircuitBreakerClassification.md) | Rules that decide which exceptions are recorded as failures and which are ignored. |
| `string DefaultKey { get; set; }` | `string` | Key used by the parameterless overloads of Execute, RecordSuccess and RecordFailure. |
| `bool Enabled { get; set; }` | `bool` | Master switch that turns the whole circuit breaker on or off. |
| `TsgcCircuitBreakerFallback Fallback { get; }` | [TsgcCircuitBreakerFallback](../types/TsgcCircuitBreakerFallback.md) | Alternative payload returned through OnFallback while the circuit is Open. |
| `string LastError { get; }` | `string` | |
| `TsgcCircuitBreakerMetrics Metrics { get; }` | [TsgcCircuitBreakerMetrics](../types/TsgcCircuitBreakerMetrics.md) | Read-only aggregate counters exposed for dashboards, logging and alerting. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcCircuitBreakerEndpointList PerEndpoint { get; }` | [TsgcCircuitBreakerEndpointList](../types/TsgcCircuitBreakerEndpointList.md) | Collection of pattern-based overrides that apply different Thresholds/Recovery per host. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcCircuitBreakerRecovery Recovery { get; }` | [TsgcCircuitBreakerRecovery](../types/TsgcCircuitBreakerRecovery.md) | Half-open retry policy that governs how an Open circuit transitions back to Closed. |
| `string ServerKey { get; set; }` | `string` | Key used by the server-side integration hooks (IsConnectionAllowed, IsMessageAllowed, RecordMessageError, RecordMessageSuccess). |
| `TsgcCircuitBreakerThresholds Thresholds { get; }` | [TsgcCircuitBreakerThresholds](../types/TsgcCircuitBreakerThresholds.md) | Conditions that trip the circuit from Closed to Open (failure counts, failure rate and slow-call rate). |
| `TsgcCircuitBreakerWindow TimeWindow { get; }` | [TsgcCircuitBreakerWindow](../types/TsgcCircuitBreakerWindow.md) | Rolling window (width and bucket count) against which all thresholds are evaluated. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnCallRejected` | [TsgcCircuitBreakerOnCallRejected](../types/TsgcCircuitBreakerOnCallRejected.md) | Fired when the breaker refuses a call because the circuit is Open or the HalfOpen trial budget is exhausted. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFailureRecorded` | [TsgcCircuitBreakerOnFailureRecorded](../types/TsgcCircuitBreakerOnFailureRecorded.md) | Fired every time a failure is recorded against a circuit, after Classification has accepted it. |
| `OnFallback` | [TsgcCircuitBreakerOnFallback](../types/TsgcCircuitBreakerOnFallback.md) | Fired just before a fallback response is returned while the circuit is Open; the handler may replace the payload. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSlowCall` | [TsgcCircuitBreakerOnSlowCall](../types/TsgcCircuitBreakerOnSlowCall.md) | Fired when a successful call exceeds Thresholds.SlowCallDurationMs. |
| `OnStateChange` | [TsgcCircuitBreakerOnStateChange](../types/TsgcCircuitBreakerOnStateChange.md) | Fired when a circuit transitions between Closed, Open and HalfOpen. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `bool Execute(string aKey, Action aAction)` | `bool` | Runs a protected action; checks IsCallAllowed first and records success / failure / slow automatically. |
| `bool Execute(Action aAction)` | `bool` | Runs a protected action; checks IsCallAllowed first and records success / failure / slow automatically. |
| `bool ExecuteWithResult(string aKey, Func<object> aAction, out object aResult)` | `bool` | Runs a protected action that returns a TObject and reports the result via an out parameter. |
| `void ForceClose(string aKey)` | `void` | Manually moves the circuit for the given key back to the Closed state. |
| `void ForceOpen(string aKey)` | `void` | Manually moves the circuit for the given key into the Open state. |
| `double GetFailureRate(string aKey)` | `double` | |
| `DateTime GetLastStateChange(string aKey)` | `DateTime` | |
| `string[] GetOpenBreakers()` | `string[]` | |
| `TsgcCircuitState GetState(string aKey)` | [TsgcCircuitState](../types/TsgcCircuitState.md) | |
| `long GetTotalCalls(string aKey)` | `long` | |
| `bool IsCallAllowed(string aKey)` | `bool` | Returns True when a new call is currently allowed for the given key; advances HalfOpen trial accounting. |
| `bool IsConnectionAllowed(string aIP)` | `bool` | Server-side gatekeeper that returns False while the ServerKey circuit is Open. |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` | Server-side gatekeeper that returns False when the ServerKey circuit is Open and rejects the message. |
| `void LoadStateFromFile(string aFileName)` | `void` | Restores circuit states and counters from a file previously written by SaveStateToFile. |
| `void QueueClear()` | `void` | |
| `void RecordFailure(string aKey, string aException)` | `void` | Records a failure against a key; applies Classification, updates counters and may open the circuit. |
| `void RecordFailure(string aException)` | `void` | Records a failure against a key; applies Classification, updates counters and may open the circuit. |
| `void RecordMessageError(string aIP, string aException)` | `void` | Server-side hook that records a message failure on ServerKey. |
| `void RecordMessageSuccess(string aIP)` | `void` | Server-side hook that records a successful message on ServerKey. |
| `void RecordSuccess(string aKey)` | `void` | Records a successful call; advances HalfOpen -> Closed when trial calls succeed. |
| `void RecordSuccess()` | `void` | Records a successful call; advances HalfOpen -> Closed when trial calls succeed. |
| `void RegisterConnection(string aIP)` | `void` | Server-side hook that tracks a new connection (reserved for future per-IP metrics). |
| `void Reset(string aKey)` | `void` | Clears the state, rolling-window counters and last-success payload for a single key. |
| `void ResetAll()` | `void` | Clears every tracked circuit, every rolling-window counter and all aggregate Metrics. |
| `void SaveStateToFile(string aFileName)` | `void` | Persists every tracked circuit's state and counters to a file so they survive a restart. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void UnregisterConnection(string aIP)` | `void` | Server-side hook that stops tracking a disconnected connection (counterpart of RegisterConnection). |

## Method details

### Execute

Runs a protected action; checks IsCallAllowed first and records success / failure / slow automatically.

```csharp
bool Execute(string aKey, Action aAction);
bool Execute(Action aAction);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key the call belongs to — usually a hostname (`'api.openai.com'`) or a logical service name. Each key owns its own state, counters and thresholds. |
| `aAction` | `Action` | Anonymous procedure to run under the breaker. Any exception raised inside is classified and (if recorded) advances the failure counters before being re-raised to the caller. |

**Returns:** True if the action was executed (circuit Closed or HalfOpen trial allowed), False if it was rejected because the circuit was Open. When rejected the OnCallRejected event fires and, if Fallback is enabled, OnFallback fires next. True if the action ran, False if it was rejected because the circuit is Open. (`bool`)

**Remarks**

The overload with explicit `aKey` evaluates IsCallAllowed(aKey) first. If allowed, it measures the action duration, calls RecordSuccess or RecordFailure according to the outcome (and RecordSlow when `aDurationMs >= Thresholds.SlowCallDurationMs`), then re-raises any exception to the caller. Requires Delphi 2009+ because it uses `TProc`. When the circuit is Open and Fallback.Enabled is True the OnFallback event fires so the caller can serve a cached payload; when Fallback is disabled the method returns False silently. Do not assume Execute suppresses exceptions: it still lets the caller see failures — the breaker only tracks them.

Shortcut for the two-argument overload that uses DefaultKey as the circuit key. Requires Delphi 2009+. Set DefaultKey to a meaningful name (`'openai-api'`, `'payment-gateway'`) before calling so Metrics, OnStateChange and OnCallRejected report a readable label.

### ExecuteWithResult

Runs a protected action that returns a TObject and reports the result via an out parameter.

```csharp
bool ExecuteWithResult(string aKey, Func<object> aAction, out object aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key the call belongs to — usually a hostname or logical service name. |
| `aAction` | `Func<object>` | Anonymous function that performs the work and returns a TObject (the caller owns the lifetime of the returned object). |
| `aResult` | `out object` | Receives the TObject returned by `aAction` on success; set to `nil` when the call was rejected by the breaker. |

**Returns:** True if the action executed and `aResult` carries its return value, False if the call was rejected because the circuit is Open (in which case `aResult` is `nil`). (`bool`)

**Remarks**

Variant of Execute for actions that produce a result. Requires Delphi 2009+ because of `TFunc<TObject>`. Accounting is identical to Execute: IsCallAllowed is checked first, duration and outcome drive RecordSuccess / RecordFailure / RecordSlow, and exceptions are classified and re-raised. The returned object is owned by the caller — free it after use unless it is owned by another object. When rejected, OnCallRejected fires and OnFallback runs if Fallback.Enabled is True; note that OnFallback carries a `var string` payload, so returning a TObject fallback is the caller's responsibility.

### ForceClose

Manually moves the circuit for the given key back to the Closed state.

```csharp
void ForceClose(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key to force Closed — usually the hostname of the upstream service. |

**Remarks**

Operator override that pushes the circuit directly to the Closed state, ending any cooldown or HalfOpen probe in progress. Rolling-window counters are cleared when Recovery.AutoReset is True (the default) so the next evaluation starts with a clean slate. OnStateChange fires with the new state. Use when you know an upstream has recovered and want to resume traffic immediately instead of waiting for CooldownSec to elapse; or as the final step after ForceOpen during a maintenance window.

### ForceOpen

Manually moves the circuit for the given key into the Open state.

```csharp
void ForceOpen(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key to force Open — usually the hostname of the upstream service. |

**Remarks**

Operator override that pushes the circuit straight to the Open state, bypassing Thresholds entirely. Useful during maintenance windows, graceful drain, or when an operator knows an upstream is unhealthy and wants to stop hammering it before the rolling-window thresholds catch up. The timer that governs the Open -> HalfOpen transition is restarted using Recovery.CooldownSec, so the circuit will still probe for recovery afterwards. OnStateChange fires with the new state. Call ForceClose or Reset to exit the Open state early.

### IsCallAllowed

Returns True when a new call is currently allowed for the given key; advances HalfOpen trial accounting.

```csharp
bool IsCallAllowed(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key to check — usually the hostname of the upstream service. Each key owns its own state and counters. |

**Returns:** True when the circuit is Closed, or HalfOpen with remaining trial calls; False when Open or when the HalfOpen trial budget is exhausted. Returns True unconditionally while Enabled is False. (`bool`)

**Remarks**

Core gatekeeper consulted by Execute / ExecuteWithResult and by the HTTP API client integration before every outbound request. If the circuit is Open and CooldownSec has elapsed, IsCallAllowed also performs the Open -> HalfOpen transition and decrements the trial-call budget. When it returns False the internal TotalRejected counter is incremented and OnCallRejected fires with a short reason string (for example `'Circuit Open'`). Call this from custom code when you want to check state without actually running a protected action — for example to decide whether to skip a step and fall straight to a fallback.

### IsConnectionAllowed

Server-side gatekeeper that returns False while the ServerKey circuit is Open.

```csharp
bool IsConnectionAllowed(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the inbound connection. Accepted for logging and future per-IP metrics; the actual decision is taken against ServerKey. |

**Returns:** True when the ServerKey circuit is Closed or HalfOpen, False when it is Open. Returns True unconditionally while Enabled is False. (`bool`)

**Remarks**

Server-side self-protection helper: delegates to IsCallAllowed(ServerKey). Call it from the server's OnConnect / BeforeAccept handlers and disconnect the peer when it returns False so new clients are turned away while the server is in the Open state (for example while a critical downstream is down). The method only returns True / False — it does not log or disconnect by itself. The primary use of this component is client-side protection of outbound HTTP API calls; connection-allowance is a secondary server-integration hook.

### IsMessageAllowed

Server-side gatekeeper that returns False when the ServerKey circuit is Open and rejects the message.

```csharp
bool IsMessageAllowed(string aIP, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the sender. Accepted for logging and future per-IP metrics. |
| `aMessage` | `string` | Optional message payload or identifier — accepted so future releases can apply content-based classification; ignored by the current evaluation. |

**Returns:** True when the ServerKey circuit is Closed or HalfOpen with a remaining trial, False when Open. Returns True unconditionally while Enabled is False. (`bool`)

**Remarks**

Server-side self-protection helper: delegates to IsCallAllowed(ServerKey). Call it from the server's OnMessage / BeforeMessage handlers and drop the message when it returns False so incoming traffic is shed while the server circuit is Open. Combine with RecordMessageSuccess / RecordMessageError so message-processing outcomes feed back into the breaker. This is a secondary server-integration hook — the primary use of the component is client-side protection of outbound HTTP API calls.

### LoadStateFromFile

Restores circuit states and counters from a file previously written by SaveStateToFile.

```csharp
void LoadStateFromFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Path of a file previously produced by SaveStateToFile. The method silently returns if the file does not exist — first-start scenarios are therefore safe. |

**Remarks**

Reconstitutes every key's state, rolling-window counters and last state-change timestamp from a snapshot written by SaveStateToFile. Call once at startup before traffic starts flowing so the breaker resumes from its last-known state instead of starting cold — preventing a just-restarted process from immediately hammering an upstream that was known to be Open. When the file is missing the method is a no-op (first-start safety). Only runtime state is restored; configuration must be set programmatically or come from the design-time property values.

### RecordFailure

Records a failure against a key; applies Classification, updates counters and may open the circuit.

```csharp
void RecordFailure(string aKey, string aException);
void RecordFailure(string aException);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key the failure belongs to — usually the hostname of the upstream service. |
| `aException` | `string` | Optional exception text in the form `ClassName: Message`, passed to Classification to decide whether to record or ignore. When empty the failure is always recorded. |

**Remarks**

Runs `aException` through the Classification rules first: matches in IgnoreExceptions are dropped (neither success nor failure), everything else increments the rolling-window failure counter and Metrics.TotalFailures / Metrics.TotalCalls. The OnFailureRecorded event fires for every recorded failure. EvaluateTransition is then called, which may move Closed -> Open when Thresholds.FailureCount / FailureRatePercent is reached, or HalfOpen -> Open when a trial call fails. Call RecordFailure explicitly only when you manage the call yourself (not through Execute); the HTTP API client integration already records failures on any raised exception.

Shortcut that records a failure against DefaultKey. Use when a single breaker protects exactly one logical dependency. Set DefaultKey to a meaningful label before calling so Metrics and OnFailureRecorded report a readable key.

### RecordMessageError

Server-side hook that records a message failure on ServerKey.

```csharp
void RecordMessageError(string aIP, string aException);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the connection that delivered the failing message. Accepted for logging and future per-IP metrics. |
| `aException` | `string` | Optional exception text (`ClassName: Message`) passed to Classification so server-side business errors can be ignored. |

**Remarks**

WebSocket-message flavored failure recorder for server-side self-protection. Delegates to RecordFailure(ServerKey, aException) — the IP parameter is currently informational. Call from the server's OnMessage handler when processing fails so the breaker can trip itself Open if the server is overwhelmed (for example by a burst of malformed messages or a dependent downstream that has fallen over). OnFailureRecorded fires with ServerKey as the key. Returns immediately when Enabled is False.

### RecordMessageSuccess

Server-side hook that records a successful message on ServerKey.

```csharp
void RecordMessageSuccess(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the connection that delivered the message. Accepted for logging and future per-IP metrics; the actual accounting goes against ServerKey. |

**Remarks**

WebSocket-message flavored success recorder for server-side self-protection. Delegates to RecordSuccess(ServerKey) — the IP parameter is currently informational and is used by future per-IP metrics. Call from the server's OnMessage handler after the message has been processed successfully so the breaker can evaluate its HalfOpen -> Closed transition if the server was recovering. Returns immediately when Enabled is False.

### RecordSuccess

Records a successful call; advances HalfOpen -> Closed when trial calls succeed.

```csharp
void RecordSuccess(string aKey);
void RecordSuccess();
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key the success belongs to — usually the hostname of the upstream service. |

**Remarks**

Updates the rolling-window counters for the key, increments Metrics.TotalSuccesses and Metrics.TotalCalls, and evaluates the transition machine. In the HalfOpen state, every recorded success decrements the remaining trial budget; when it reaches zero the circuit transitions HalfOpen -> Closed and OnStateChange fires. Call RecordSuccess explicitly only when you manage the call yourself (not through Execute); the HTTP API client integration already records success on every 2xx response.

Shortcut that records a success against DefaultKey. Use when a single breaker protects exactly one logical dependency and passing the key on every call adds no value. Set DefaultKey to a meaningful label (for example `'payment-gateway'`) before calling so Metrics and OnStateChange are readable.

### RegisterConnection

Server-side hook that tracks a new connection (reserved for future per-IP metrics).

```csharp
void RegisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the newly accepted connection. |

**Remarks**

Reserved hook currently implemented as a no-op when SGC_CIRCUITBREAKER is enabled — future releases will use it to track per-IP connection counts so the breaker can raise OnFailureRecorded / OnCallRejected at the IP granularity. Call it from the server's OnConnect handler after IsConnectionAllowed returns True, and pair every call with UnregisterConnection in OnDisconnect so the tracking stays balanced. Safe to call today — it guarantees forward compatibility with no observable behavior change.

### Reset

Clears the state, rolling-window counters and last-success payload for a single key.

```csharp
void Reset(string aKey);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aKey` | `string` | Circuit key to reset — usually the hostname of the upstream service. |

**Remarks**

Clears the per-key rolling-window counters, resets the state back to Closed and drops any cached last-success payload held for Fallback.UseLastSuccess. Aggregate Metrics counters are not affected — use ResetAll to zero them too. OnStateChange fires when the key was not already Closed. Typical use: after correcting a configuration or after a known-transient incident ends, reset the affected key so it starts fresh without waiting for the rolling window to expire.

### ResetAll

Clears every tracked circuit, every rolling-window counter and all aggregate Metrics.

```csharp
void ResetAll();
```

**Remarks**

Drops every per-key state and every per-key rolling-window counter, and zeros all fields of Metrics (TotalCalls, TotalSuccesses, TotalFailures, TotalRejected, CurrentOpenBreakers, AverageLatencyMs). Equivalent to calling Reset on every key plus zeroing the aggregates. OnStateChange fires for each key that was not already Closed. Typical use: at service startup to discard a stale persisted state, or during integration tests to isolate one scenario from the next. Use Reset(key) when you only need to clear a single circuit.

### SaveStateToFile

Persists every tracked circuit's state and counters to a file so they survive a restart.

```csharp
void SaveStateToFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Absolute or relative path of the file to write. The file is overwritten; the parent directory must already exist. |

**Remarks**

Serializes every key's current state, rolling-window counters and last state-change timestamp to a single file so a process restart can resume with a warm breaker. The write is atomic relative to concurrent RecordSuccess / RecordFailure calls — internal critical sections serialize access. Call periodically from a TTimer (for example every 60 seconds) or during graceful shutdown. Use LoadStateFromFile at startup to restore. Configuration (Thresholds, Recovery, Fallback, Classification, PerEndpoint) is **not** persisted — only runtime state. Any I/O error raised by the OS propagates to the caller.

### UnregisterConnection

Server-side hook that stops tracking a disconnected connection (counterpart of RegisterConnection).

```csharp
void UnregisterConnection(string aIP);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aIP` | `string` | Peer IP address of the connection that was just closed. |

**Remarks**

Reserved hook currently implemented as a no-op, paired with RegisterConnection and reserved for future per-IP metrics. Call from the server's OnDisconnect handler so every RegisterConnection has a matching UnregisterConnection. Safe to call today; it guarantees forward compatibility with no observable behavior change.


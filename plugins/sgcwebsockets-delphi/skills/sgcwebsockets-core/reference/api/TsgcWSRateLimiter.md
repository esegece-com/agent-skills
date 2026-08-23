# TsgcWSRateLimiter

unit: sgcWebSocket_Server_RateLimiter
Edition: Professional

Add `sgcWebSocket_Server_RateLimiter` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
| `OnThrottled: TsgcRateLimitOnThrottled` | [TsgcRateLimitOnThrottled](../types/TsgcRateLimitOnThrottled.md) | `__property TsgcRateLimitOnThrottled * OnThrottled;` | Fired when a request is rejected by the strategy or burst protection. |
| `OnQuotaExceeded: TsgcRateLimitOnQuotaExceeded` | [TsgcRateLimitOnQuotaExceeded](../types/TsgcRateLimitOnQuotaExceeded.md) | `__property TsgcRateLimitOnQuotaExceeded * OnQuotaExceeded;` | Fired when a long-term quota is reached for a key. |
| `OnStateChange: TsgcRateLimitOnStateChange` | [TsgcRateLimitOnStateChange](../types/TsgcRateLimitOnStateChange.md) | `__property TsgcRateLimitOnStateChange * OnStateChange;` | Fired when the Token Bucket size changes for a key. |

## Methods

Delphi

```pascal
function IsAllowed(const aKey: string; aCost: Integer = 1): Boolean;
function Consume(const aKey: string; aCost: Integer = 1) : TsgcRateLimitResult;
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
TsgcRateLimitResult * __fastcall Consume(const UnicodeString aKey, int aCost = 1);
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


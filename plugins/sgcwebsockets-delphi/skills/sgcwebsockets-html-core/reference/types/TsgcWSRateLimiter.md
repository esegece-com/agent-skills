# TsgcWSRateLimiter

kind: class
unit: sgcWebSocket_Server_RateLimiter

## Properties

| Delphi | Type |
| --- | --- |
| `Enabled: Boolean` | `Boolean` |
| `StorageFile: string` | `string` |
| `TokenBucket: TsgcRateLimitTokenBucket` | `TsgcRateLimitTokenBucket` |
| `SlidingWindow: TsgcRateLimitSlidingWindow` | `TsgcRateLimitSlidingWindow` |
| `FixedWindow: TsgcRateLimitFixedWindow` | `TsgcRateLimitFixedWindow` |
| `PerIP: TsgcRateLimitRule` | `TsgcRateLimitRule` |
| `PerAPIKey: TsgcRateLimitRule` | `TsgcRateLimitRule` |
| `PerUser: TsgcRateLimitRule` | `TsgcRateLimitRule` |
| `PerEndpoint: TsgcRateLimitRuleList` | `TsgcRateLimitRuleList` |
| `Quotas: TsgcRateLimitQuotaList` | `TsgcRateLimitQuotaList` |
| `BurstProtection: TsgcRateLimitBurst` | `TsgcRateLimitBurst` |
| `Response: TsgcRateLimitResponse` | `TsgcRateLimitResponse` |
| `Stats: TsgcRateLimitStats (read-only)` | `TsgcRateLimitStats` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnThrottled: TsgcRateLimitOnThrottled` | `TsgcRateLimitOnThrottled` |
| `OnQuotaExceeded: TsgcRateLimitOnQuotaExceeded` | `TsgcRateLimitOnQuotaExceeded` |
| `OnStateChange: TsgcRateLimitOnStateChange` | `TsgcRateLimitOnStateChange` |

## Methods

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


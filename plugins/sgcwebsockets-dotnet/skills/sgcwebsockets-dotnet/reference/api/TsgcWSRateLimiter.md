# TsgcWSRateLimiter

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_RateLimiter

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcRateLimitBurst BurstProtection { get; }` | [TsgcRateLimitBurst](../types/TsgcRateLimitBurst.md) |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcRateLimitFixedWindow FixedWindow { get; }` | [TsgcRateLimitFixedWindow](../types/TsgcRateLimitFixedWindow.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcRateLimitRule PerAPIKey { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) |
| `TsgcRateLimitRuleList PerEndpoint { get; }` | [TsgcRateLimitRuleList](../types/TsgcRateLimitRuleList.md) |
| `TsgcRateLimitRule PerIP { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) |
| `TsgcRateLimitRule PerUser { get; }` | [TsgcRateLimitRule](../types/TsgcRateLimitRule.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcRateLimitQuotaList Quotas { get; }` | [TsgcRateLimitQuotaList](../types/TsgcRateLimitQuotaList.md) |
| `TsgcRateLimitResponse Response { get; }` | [TsgcRateLimitResponse](../types/TsgcRateLimitResponse.md) |
| `TsgcRateLimitSlidingWindow SlidingWindow { get; }` | [TsgcRateLimitSlidingWindow](../types/TsgcRateLimitSlidingWindow.md) |
| `TsgcRateLimitStats Stats { get; }` | [TsgcRateLimitStats](../types/TsgcRateLimitStats.md) |
| `string StorageFile { get; set; }` | `string` |
| `TsgcRateLimitTokenBucket TokenBucket { get; }` | [TsgcRateLimitTokenBucket](../types/TsgcRateLimitTokenBucket.md) |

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
| `OnQuotaExceeded` | [TsgcRateLimitOnQuotaExceeded](../types/TsgcRateLimitOnQuotaExceeded.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnStateChange` | [TsgcRateLimitOnStateChange](../types/TsgcRateLimitOnStateChange.md) |
| `OnThrottled` | [TsgcRateLimitOnThrottled](../types/TsgcRateLimitOnThrottled.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRateLimitResult Consume(string aKey, int aCost)` | [TsgcRateLimitResult](../types/TsgcRateLimitResult.md) |
| `void Dispose()` | `void` |
| `int GetRemaining(string aKey)` | `int` |
| `int GetRetryAfter(string aKey)` | `int` |
| `bool IsAllowed(string aKey, int aCost)` | `bool` |
| `bool IsConnectionAllowed(string aIP)` | `bool` |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` |
| `void LoadStateFromFile(string aFileName)` | `void` |
| `void LoadStateFromStream(Stream aStream)` | `void` |
| `void QueueClear()` | `void` |
| `void RegisterConnection(string aIP)` | `void` |
| `void Reset(string aKey)` | `void` |
| `void ResetAll()` | `void` |
| `void SaveStateToFile(string aFileName)` | `void` |
| `void SaveStateToStream(Stream aStream)` | `void` |
| `void SetBurstProtection(TsgcRateLimitBurst aValue)` | `void` |
| `void SetFixedWindow(TsgcRateLimitFixedWindow aValue)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SetPerAPIKey(TsgcRateLimitRule aValue)` | `void` |
| `void SetPerEndpoint(TsgcRateLimitRuleList aValue)` | `void` |
| `void SetPerIP(TsgcRateLimitRule aValue)` | `void` |
| `void SetPerUser(TsgcRateLimitRule aValue)` | `void` |
| `void SetQuotas(TsgcRateLimitQuotaList aValue)` | `void` |
| `void SetResponse(TsgcRateLimitResponse aValue)` | `void` |
| `void SetSlidingWindow(TsgcRateLimitSlidingWindow aValue)` | `void` |
| `void SetTokenBucket(TsgcRateLimitTokenBucket aValue)` | `void` |
| `void UnregisterConnection(string aIP)` | `void` |


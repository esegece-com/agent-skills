# TsgcWSCircuitBreaker

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcCircuitBreakerClassification Classification { get; }` | [TsgcCircuitBreakerClassification](TsgcCircuitBreakerClassification.md) |
| `string DefaultKey { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcCircuitBreakerFallback Fallback { get; }` | [TsgcCircuitBreakerFallback](TsgcCircuitBreakerFallback.md) |
| `string LastError { get; }` | `string` |
| `TsgcCircuitBreakerMetrics Metrics { get; }` | [TsgcCircuitBreakerMetrics](TsgcCircuitBreakerMetrics.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcCircuitBreakerEndpointList PerEndpoint { get; }` | [TsgcCircuitBreakerEndpointList](TsgcCircuitBreakerEndpointList.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcCircuitBreakerRecovery Recovery { get; }` | [TsgcCircuitBreakerRecovery](TsgcCircuitBreakerRecovery.md) |
| `string ServerKey { get; set; }` | `string` |
| `TsgcCircuitBreakerThresholds Thresholds { get; }` | [TsgcCircuitBreakerThresholds](TsgcCircuitBreakerThresholds.md) |
| `TsgcCircuitBreakerWindow TimeWindow { get; }` | [TsgcCircuitBreakerWindow](TsgcCircuitBreakerWindow.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnCallRejected` | [TsgcCircuitBreakerOnCallRejected](TsgcCircuitBreakerOnCallRejected.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFailureRecorded` | [TsgcCircuitBreakerOnFailureRecorded](TsgcCircuitBreakerOnFailureRecorded.md) |
| `OnFallback` | [TsgcCircuitBreakerOnFallback](TsgcCircuitBreakerOnFallback.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnSlowCall` | [TsgcCircuitBreakerOnSlowCall](TsgcCircuitBreakerOnSlowCall.md) |
| `OnStateChange` | [TsgcCircuitBreakerOnStateChange](TsgcCircuitBreakerOnStateChange.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool Execute(string aKey, Action aAction)` | `bool` |
| `bool Execute(Action aAction)` | `bool` |
| `bool ExecuteWithResult(string aKey, Func<object> aAction, out object aResult)` | `bool` |
| `void ForceClose(string aKey)` | `void` |
| `void ForceOpen(string aKey)` | `void` |
| `double GetFailureRate(string aKey)` | `double` |
| `DateTime GetLastStateChange(string aKey)` | `DateTime` |
| `string[] GetOpenBreakers()` | `string[]` |
| `TsgcCircuitState GetState(string aKey)` | [TsgcCircuitState](TsgcCircuitState.md) |
| `long GetTotalCalls(string aKey)` | `long` |
| `bool IsCallAllowed(string aKey)` | `bool` |
| `bool IsConnectionAllowed(string aIP)` | `bool` |
| `bool IsMessageAllowed(string aIP, string aMessage)` | `bool` |
| `void LoadStateFromFile(string aFileName)` | `void` |
| `void QueueClear()` | `void` |
| `void RecordFailure(string aKey, string aException)` | `void` |
| `void RecordFailure(string aException)` | `void` |
| `void RecordMessageError(string aIP, string aException)` | `void` |
| `void RecordMessageSuccess(string aIP)` | `void` |
| `void RecordSuccess(string aKey)` | `void` |
| `void RecordSuccess()` | `void` |
| `void RegisterConnection(string aIP)` | `void` |
| `void Reset(string aKey)` | `void` |
| `void ResetAll()` | `void` |
| `void SaveStateToFile(string aFileName)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnregisterConnection(string aIP)` | `void` |


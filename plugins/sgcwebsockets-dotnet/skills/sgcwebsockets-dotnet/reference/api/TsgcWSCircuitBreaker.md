# TsgcWSCircuitBreaker

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_CircuitBreaker

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcCircuitBreakerClassification Classification { get; }` | [TsgcCircuitBreakerClassification](../types/TsgcCircuitBreakerClassification.md) |
| `string DefaultKey { get; set; }` | `string` |
| `bool Enabled { get; set; }` | `bool` |
| `TsgcCircuitBreakerFallback Fallback { get; }` | [TsgcCircuitBreakerFallback](../types/TsgcCircuitBreakerFallback.md) |
| `string LastError { get; }` | `string` |
| `TsgcCircuitBreakerMetrics Metrics { get; }` | [TsgcCircuitBreakerMetrics](../types/TsgcCircuitBreakerMetrics.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcCircuitBreakerEndpointList PerEndpoint { get; }` | [TsgcCircuitBreakerEndpointList](../types/TsgcCircuitBreakerEndpointList.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcCircuitBreakerRecovery Recovery { get; }` | [TsgcCircuitBreakerRecovery](../types/TsgcCircuitBreakerRecovery.md) |
| `string ServerKey { get; set; }` | `string` |
| `TsgcCircuitBreakerThresholds Thresholds { get; }` | [TsgcCircuitBreakerThresholds](../types/TsgcCircuitBreakerThresholds.md) |
| `TsgcCircuitBreakerWindow TimeWindow { get; }` | [TsgcCircuitBreakerWindow](../types/TsgcCircuitBreakerWindow.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCallRejected` | [TsgcCircuitBreakerOnCallRejected](../types/TsgcCircuitBreakerOnCallRejected.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFailureRecorded` | [TsgcCircuitBreakerOnFailureRecorded](../types/TsgcCircuitBreakerOnFailureRecorded.md) |
| `OnFallback` | [TsgcCircuitBreakerOnFallback](../types/TsgcCircuitBreakerOnFallback.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSlowCall` | [TsgcCircuitBreakerOnSlowCall](../types/TsgcCircuitBreakerOnSlowCall.md) |
| `OnStateChange` | [TsgcCircuitBreakerOnStateChange](../types/TsgcCircuitBreakerOnStateChange.md) |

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
| `TsgcCircuitState GetState(string aKey)` | [TsgcCircuitState](../types/TsgcCircuitState.md) |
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


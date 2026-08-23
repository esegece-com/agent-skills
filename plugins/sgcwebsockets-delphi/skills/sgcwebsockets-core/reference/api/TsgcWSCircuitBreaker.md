# TsgcWSCircuitBreaker

unit: sgcWebSocket_CircuitBreaker
Edition: Professional

Add `sgcWebSocket_CircuitBreaker` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` | Master switch that turns the whole circuit breaker on or off. |
| `DefaultKey: string` | `string` | `__property UnicodeString DefaultKey;` | Key used by the parameterless overloads of Execute, RecordSuccess and RecordFailure. |
| `ServerKey: string` | `string` | `__property UnicodeString ServerKey;` | Key used by the server-side integration hooks (IsConnectionAllowed, IsMessageAllowed, RecordMessageError, RecordMessageSuccess). |
| `Thresholds: TsgcCircuitBreakerThresholds` | [TsgcCircuitBreakerThresholds](../types/TsgcCircuitBreakerThresholds.md) | `__property TsgcCircuitBreakerThresholds * Thresholds;` | Conditions that trip the circuit from Closed to Open (failure counts, failure rate and slow-call rate). |
| `TimeWindow: TsgcCircuitBreakerWindow` | [TsgcCircuitBreakerWindow](../types/TsgcCircuitBreakerWindow.md) | `__property TsgcCircuitBreakerWindow * TimeWindow;` | Rolling window (width and bucket count) against which all thresholds are evaluated. |
| `Recovery: TsgcCircuitBreakerRecovery` | [TsgcCircuitBreakerRecovery](../types/TsgcCircuitBreakerRecovery.md) | `__property TsgcCircuitBreakerRecovery * Recovery;` | Half-open retry policy that governs how an Open circuit transitions back to Closed. |
| `Fallback: TsgcCircuitBreakerFallback` | [TsgcCircuitBreakerFallback](../types/TsgcCircuitBreakerFallback.md) | `__property TsgcCircuitBreakerFallback * Fallback;` | Alternative payload returned through OnFallback while the circuit is Open. |
| `Classification: TsgcCircuitBreakerClassification` | [TsgcCircuitBreakerClassification](../types/TsgcCircuitBreakerClassification.md) | `__property TsgcCircuitBreakerClassification * Classification;` | Rules that decide which exceptions are recorded as failures and which are ignored. |
| `PerEndpoint: TsgcCircuitBreakerEndpointList` | [TsgcCircuitBreakerEndpointList](../types/TsgcCircuitBreakerEndpointList.md) | `__property TsgcCircuitBreakerEndpointList * PerEndpoint;` | Collection of pattern-based overrides that apply different Thresholds/Recovery per host. |
| `Metrics: TsgcCircuitBreakerMetrics (read-only)` | [TsgcCircuitBreakerMetrics](../types/TsgcCircuitBreakerMetrics.md) | `__property TsgcCircuitBreakerMetrics * Metrics /* read-only */;` | Read-only aggregate counters exposed for dashboards, logging and alerting. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStateChange: TsgcCircuitBreakerOnStateChange` | [TsgcCircuitBreakerOnStateChange](../types/TsgcCircuitBreakerOnStateChange.md) | `__property TsgcCircuitBreakerOnStateChange * OnStateChange;` | Fired when a circuit transitions between Closed, Open and HalfOpen. |
| `OnCallRejected: TsgcCircuitBreakerOnCallRejected` | [TsgcCircuitBreakerOnCallRejected](../types/TsgcCircuitBreakerOnCallRejected.md) | `__property TsgcCircuitBreakerOnCallRejected * OnCallRejected;` | Fired when the breaker refuses a call because the circuit is Open or the HalfOpen trial budget is exhausted. |
| `OnFallback: TsgcCircuitBreakerOnFallback` | [TsgcCircuitBreakerOnFallback](../types/TsgcCircuitBreakerOnFallback.md) | `__property TsgcCircuitBreakerOnFallback * OnFallback;` | Fired just before a fallback response is returned while the circuit is Open; the handler may replace the payload. |
| `OnFailureRecorded: TsgcCircuitBreakerOnFailureRecorded` | [TsgcCircuitBreakerOnFailureRecorded](../types/TsgcCircuitBreakerOnFailureRecorded.md) | `__property TsgcCircuitBreakerOnFailureRecorded * OnFailureRecorded;` | Fired every time a failure is recorded against a circuit, after Classification has accepted it. |
| `OnSlowCall: TsgcCircuitBreakerOnSlowCall` | [TsgcCircuitBreakerOnSlowCall](../types/TsgcCircuitBreakerOnSlowCall.md) | `__property TsgcCircuitBreakerOnSlowCall * OnSlowCall;` | Fired when a successful call exceeds Thresholds.SlowCallDurationMs. |

## Methods

Delphi

```pascal
function Execute(const aKey: string; aAction: TProc): Boolean;
function ExecuteWithResult(const aKey: string; aAction: TFunc<TObject>; out aResult: TObject): Boolean;
procedure RecordSuccess(const aKey: string);
procedure RecordFailure(const aKey: string; const aException: string = '');
procedure ForceOpen(const aKey: string);
procedure ForceClose(const aKey: string);
procedure Reset(const aKey: string);
procedure ResetAll;
function GetState(const aKey: string): TsgcCircuitState;
function IsCallAllowed(const aKey: string): Boolean;
function GetFailureRate(const aKey: string): Double;
function GetTotalCalls(const aKey: string): Int64;
function GetLastStateChange(const aKey: string): TDateTime;
function GetOpenBreakers: TsgcCircuitBreakerKeyArray;
procedure SaveStateToFile(const aFileName: string);
procedure LoadStateFromFile(const aFileName: string);
function IsConnectionAllowed(const aIP: string): Boolean;
function IsMessageAllowed(const aIP: string; const aMessage: string = ''): Boolean;
procedure RegisterConnection(const aIP: string);
procedure UnregisterConnection(const aIP: string);
procedure RecordMessageError(const aIP: string; const aException: string = '');
procedure RecordMessageSuccess(const aIP: string);
```

C++Builder

```cpp
bool __fastcall Execute(const UnicodeString aKey, TProc * aAction);
bool __fastcall ExecuteWithResult(const UnicodeString aKey, TFunc<TObject> * aAction, TObject * &aResult);
void __fastcall RecordSuccess(const UnicodeString aKey);
void __fastcall RecordFailure(const UnicodeString aKey, const UnicodeString aException = '');
void __fastcall ForceOpen(const UnicodeString aKey);
void __fastcall ForceClose(const UnicodeString aKey);
void __fastcall Reset(const UnicodeString aKey);
void __fastcall ResetAll();
TsgcCircuitState * __fastcall GetState(const UnicodeString aKey);
bool __fastcall IsCallAllowed(const UnicodeString aKey);
double __fastcall GetFailureRate(const UnicodeString aKey);
long long __fastcall GetTotalCalls(const UnicodeString aKey);
System::TDateTime __fastcall GetLastStateChange(const UnicodeString aKey);
TsgcCircuitBreakerKeyArray * __fastcall GetOpenBreakers();
void __fastcall SaveStateToFile(const UnicodeString aFileName);
void __fastcall LoadStateFromFile(const UnicodeString aFileName);
bool __fastcall IsConnectionAllowed(const UnicodeString aIP);
bool __fastcall IsMessageAllowed(const UnicodeString aIP, const UnicodeString aMessage = '');
void __fastcall RegisterConnection(const UnicodeString aIP);
void __fastcall UnregisterConnection(const UnicodeString aIP);
void __fastcall RecordMessageError(const UnicodeString aIP, const UnicodeString aException = '');
void __fastcall RecordMessageSuccess(const UnicodeString aIP);
```

| Methods | Description |
| --- | --- |
| `Execute` | Runs a protected action; checks IsCallAllowed first and records success / failure / slow automatically. |
| `ExecuteWithResult` | Runs a protected action that returns a TObject and reports the result via an out parameter. |
| `RecordSuccess` | Records a successful call; advances HalfOpen -> Closed when trial calls succeed. |
| `RecordFailure` | Records a failure against a key; applies Classification, updates counters and may open the circuit. |
| `ForceOpen` | Manually moves the circuit for the given key into the Open state. |
| `ForceClose` | Manually moves the circuit for the given key back to the Closed state. |
| `Reset` | Clears the state, rolling-window counters and last-success payload for a single key. |
| `ResetAll` | Clears every tracked circuit, every rolling-window counter and all aggregate Metrics. |
| `IsCallAllowed` | Returns True when a new call is currently allowed for the given key; advances HalfOpen trial accounting. |
| `SaveStateToFile` | Persists every tracked circuit's state and counters to a file so they survive a restart. |
| `LoadStateFromFile` | Restores circuit states and counters from a file previously written by SaveStateToFile. |
| `IsConnectionAllowed` | Server-side gatekeeper that returns False while the ServerKey circuit is Open. |
| `IsMessageAllowed` | Server-side gatekeeper that returns False when the ServerKey circuit is Open and rejects the message. |
| `RegisterConnection` | Server-side hook that tracks a new connection (reserved for future per-IP metrics). |
| `UnregisterConnection` | Server-side hook that stops tracking a disconnected connection (counterpart of RegisterConnection). |
| `RecordMessageError` | Server-side hook that records a message failure on ServerKey. |
| `RecordMessageSuccess` | Server-side hook that records a successful message on ServerKey. |


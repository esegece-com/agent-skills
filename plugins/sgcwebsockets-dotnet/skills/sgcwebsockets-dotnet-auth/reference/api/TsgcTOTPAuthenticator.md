# TsgcTOTPAuthenticator

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAuth_TOTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTOTPAlgorithm Algorithm { get; set; }` | [TsgcTOTPAlgorithm](../types/TsgcTOTPAlgorithm.md) |
| `int Digits { get; set; }` | `int` |
| `string Issuer { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Period { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `int SecretLength { get; set; }` | `int` |
| `int Window { get; set; }` | `int` |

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
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `string GenerateCode(string aSecret)` | `string` |
| `string GenerateCode(string aSecret, long aUnixTime)` | `string` |
| `string GenerateHOTP(string aSecret, long aCounter)` | `string` |
| `void GenerateRecoveryCodes(List<string> aCodes, int aCount)` | `void` |
| `string GenerateSecret()` | `string` |
| `string GetProvisioningURI(string aAccountName, string aSecret)` | `string` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool VerifyCode(string aSecret, string aCode)` | `bool` |
| `bool VerifyCode(string aSecret, string aCode, long aUnixTime, ref long aLastTimeStep)` | `bool` |
| `bool VerifyHOTP(string aSecret, string aCode, ref long aCounter, int aLookAhead)` | `bool` |


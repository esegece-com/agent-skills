# TsgcSTUNClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Host { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TIdIPVersion IPVersion { get; set; }` | [TIdIPVersion](../types/TIdIPVersion.md) |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcSTUNPRetransmissionClient_Options RetransmissionOptions { get; set; }` | [TsgcSTUNPRetransmissionClient_Options](../types/TsgcSTUNPRetransmissionClient_Options.md) |
| `TsgcSTUNClient_Options STUNOptions { get; set; }` | [TsgcSTUNClient_Options](../types/TsgcSTUNClient_Options.md) |
| `TsgcSTUNTransport Transport { get; set; }` | [TsgcSTUNTransport](../types/TsgcSTUNTransport.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnSTUNBeforeSend` | [TsgcSTUNBeforeSendEvent](../types/TsgcSTUNBeforeSendEvent.md) |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) |
| `OnSTUNResponseError` | [TsgcSTUNResponseErrorEvent](../types/TsgcSTUNResponseErrorEvent.md) |
| `OnSTUNResponseSuccess` | [TsgcSTUNResponseSuccessEvent](../types/TsgcSTUNResponseSuccessEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void SendRequest()` | `void` |


# TsgcTURNServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string Host { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TIdIPVersion IPVersion { get; set; }` | [TIdIPVersion](../types/TIdIPVersion.md) |
| `TsgcSTUNLogFile LogFile { get; set; }` | [TsgcSTUNLogFile](../types/TsgcSTUNLogFile.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcSTUNServer_Options STUNOptions { get; set; }` | [TsgcSTUNServer_Options](../types/TsgcSTUNServer_Options.md) |
| `TsgcTURNServer_Options TURNOptions { get; set; }` | [TsgcTURNServer_Options](../types/TsgcTURNServer_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnSTUNException` | [TsgcSTUNExceptionEvent](../types/TsgcSTUNExceptionEvent.md) |
| `OnSTUNRequestAuthorization` | [TsgcSTUNRequestAuthorizationEvent](../types/TsgcSTUNRequestAuthorizationEvent.md) |
| `OnSTUNRequestError` | [TsgcSTUNRequestErrorEvent](../types/TsgcSTUNRequestErrorEvent.md) |
| `OnSTUNRequestSuccess` | [TsgcSTUNRequestSuccessEvent](../types/TsgcSTUNRequestSuccessEvent.md) |
| `OnTURNBeforeAllocate` | [TsgcTURNBeforeAllocateEvent](../types/TsgcTURNBeforeAllocateEvent.md) |
| `OnTURNChannelDataDiscarded` | [TsgcTURNChannelDataDiscardedEvent](../types/TsgcTURNChannelDataDiscardedEvent.md) |
| `OnTURNCreateAllocation` | [TsgcTURNCreateAllocationEvent](../types/TsgcTURNCreateAllocationEvent.md) |
| `OnTURNDeleteAllocation` | [TsgcTURNDeleteAllocationEvent](../types/TsgcTURNDeleteAllocationEvent.md) |
| `OnTURNMessageDiscarded` | [TsgcTURNMessageDiscardedEvent](../types/TsgcTURNMessageDiscardedEvent.md) |


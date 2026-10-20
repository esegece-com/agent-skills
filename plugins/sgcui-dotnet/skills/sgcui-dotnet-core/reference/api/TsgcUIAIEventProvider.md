# TsgcUIAIEventProvider

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore
host: none (model, shared by every host)
delphi: TsgcUIAIEventProvider (unit sgcUICore_AI)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcUIAIRequestAsyncHandler RequestAsync { get; set; }` | [TsgcUIAIRequestAsyncHandler](../types/TsgcUIAIRequestAsyncHandler.md) |
| `int Timeout { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnRequest` | [TsgcUIAIRequestEvent](../types/TsgcUIAIRequestEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string Execute(TsgcUIAIRequest aRequest)` | `string` |
| `Task<string> ExecuteAsync(TsgcUIAIRequest aRequest, CancellationToken aToken)` | `Task<string>` |


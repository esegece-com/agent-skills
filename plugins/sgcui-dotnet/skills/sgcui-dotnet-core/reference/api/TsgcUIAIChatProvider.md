# TsgcUIAIChatProvider

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcUIAIChatProvider (unit sgcUICoreWS_AI)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_Chat Chat { get; set; }` | `TsgcAI_Chat` |
| `int Timeout { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `string Execute(TsgcUIAIRequest aRequest)` | `string` |
| `Task<string> ExecuteAsync(TsgcUIAIRequest aRequest, CancellationToken aToken)` | `Task<string>` |


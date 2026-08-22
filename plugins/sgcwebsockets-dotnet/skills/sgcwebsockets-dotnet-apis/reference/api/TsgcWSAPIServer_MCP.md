# TsgcWSAPIServer_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSServerAPIMCP_Endpoint_Options EndpointOptions { get; set; }` | [TsgcWSServerAPIMCP_Endpoint_Options](../types/TsgcWSServerAPIMCP_Endpoint_Options.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSServerAPIMCP_MCPOptions MCPOptions { get; set; }` | [TsgcWSServerAPIMCP_MCPOptions](../types/TsgcWSServerAPIMCP_MCPOptions.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
| `TsgcWSServerAPIMCP_Transport_Options TransportOptions { get; set; }` | [TsgcWSServerAPIMCP_Transport_Options](../types/TsgcWSServerAPIMCP_Transport_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMCPException` | [TsgcWSServerAPIMCPExceptionEvent](../types/TsgcWSServerAPIMCPExceptionEvent.md) |
| `OnMCPInitialize` | [TsgcWSServerAPIMCPInitializeEvent](../types/TsgcWSServerAPIMCPInitializeEvent.md) |
| `OnMCPRequestPrompt` | [TsgcWSServerAPIMCPRequestPromptEvent](../types/TsgcWSServerAPIMCPRequestPromptEvent.md) |
| `OnMCPRequestResource` | [TsgcWSServerAPIMCPRequestResourceEvent](../types/TsgcWSServerAPIMCPRequestResourceEvent.md) |
| `OnMCPRequestTool` | [TsgcWSServerAPIMCPRequestToolEvent](../types/TsgcWSServerAPIMCPRequestToolEvent.md) |
| `OnMCPSessionEnd` | [TsgcWSServerAPIMCPSessionEndEvent](../types/TsgcWSServerAPIMCPSessionEndEvent.md) |
| `OnMCPSessionNew` | [TsgcWSServerAPIMCPSessionNewEvent](../types/TsgcWSServerAPIMCPSessionNewEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddPrompt(string Name, string Description)` | `void` |
| `void AddResource(string Uri, string Name, string Title, string Description, string MimeType)` | `void` |
| `void AddTool(string Name, string Description, string InputSchemaJSON)` | `void` |
| `void CreateStdio()` | `void` |
| `void RemovePrompt(string Name)` | `void` |
| `void RemoveResource(string Name)` | `void` |
| `void RemoveTool(string Name)` | `void` |
| `void RunStdio()` | `void` |
| `void SendNotificationPromptsListChanged()` | `void` |
| `void SendNotificationResourcesListChanged()` | `void` |
| `void SendNotificationToolsListChanged()` | `void` |
| `void SetPromptGetResponseText(string Description, string Role, string Text)` | `void` |
| `void SetResourceReadResponseText(string Uri, string Name, string Title, string MimeType, string Text)` | `void` |
| `void SetToolCallResponseText(string Text, bool IsError)` | `void` |


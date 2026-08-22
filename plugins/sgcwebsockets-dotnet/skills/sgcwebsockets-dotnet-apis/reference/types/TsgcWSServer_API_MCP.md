# TsgcWSServer_API_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSServerAPIMCP_Endpoint_Options EndpointOptions { get; set; }` | [TsgcWSServerAPIMCP_Endpoint_Options](TsgcWSServerAPIMCP_Endpoint_Options.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSServerAPIMCP_MCPOptions MCPOptions { get; set; }` | [TsgcWSServerAPIMCP_MCPOptions](TsgcWSServerAPIMCP_MCPOptions.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](TsgcTCPComponent_Server.md) |
| `TsgcWSServerAPIMCP_Transport_Options TransportOptions { get; set; }` | [TsgcWSServerAPIMCP_Transport_Options](TsgcWSServerAPIMCP_Transport_Options.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMCPException` | [TsgcWSServerAPIMCPExceptionEvent](TsgcWSServerAPIMCPExceptionEvent.md) |
| `OnMCPInitialize` | [TsgcWSServerAPIMCPInitializeEvent](TsgcWSServerAPIMCPInitializeEvent.md) |
| `OnMCPRequestPrompt` | [TsgcWSServerAPIMCPRequestPromptEvent](TsgcWSServerAPIMCPRequestPromptEvent.md) |
| `OnMCPRequestResource` | [TsgcWSServerAPIMCPRequestResourceEvent](TsgcWSServerAPIMCPRequestResourceEvent.md) |
| `OnMCPRequestTool` | [TsgcWSServerAPIMCPRequestToolEvent](TsgcWSServerAPIMCPRequestToolEvent.md) |
| `OnMCPSessionEnd` | [TsgcWSServerAPIMCPSessionEndEvent](TsgcWSServerAPIMCPSessionEndEvent.md) |
| `OnMCPSessionNew` | [TsgcWSServerAPIMCPSessionNewEvent](TsgcWSServerAPIMCPSessionNewEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |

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


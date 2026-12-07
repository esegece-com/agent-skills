# TsgcWSAPIServer_MCP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWSAPIServer_MCP component.

**TsgcWSAPIServer_MCP** exposes the Model Context Protocol (MCP) over an sgcWebSockets HTTP server endpoint. The component bridges incoming HTTP requests with the TsgcAI_MCP_Server engine so that MCP-compatible clients can negotiate sessions, enumerate prompts/resources/tools, and invoke tools through JSON-RPC style calls.

### Configuration

- **Place components:** The TsgcWSAPIServer_MCP component must be attached to an HTTP server, TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI using the Server property.

- **Pick an endpoint:** Adjust EndpointOptions.Endpoint if the default /mcp path should change. Requests whose document equals this path are treated as MCP calls; others fall back to the parent API’s resource handling.

- **Configure MCP settings:** Use **MCPOptions.ServerInfo** to name/version/title/icon the server, **MCPOptions.SessionTimeout** to control session lifetime, **MCPOptions.TasksSupported** to advertise the MCP tasks capability, and **MCPOptions.AuthenticationOptions** to require an API key or a custom HTTP header before any JSON-RPC call is processed.

- **Register prompts, tools, resources and resource templates:** Populate the read-only **Tools**, **Prompts**, **Resources** and **ResourceTemplates** lists exposed by the component.

- **Handle events:** Wire the published events described below to plug in business logic for session lifecycle, prompt/resource resolution, or tool execution. Exceptions can be intercepted to customize HTTP response codes.

### Built-in HTTP endpoints (no configuration required)

When the component is attached to an HTTP server, the following endpoints and behaviors are served automatically alongside `/mcp`, without any new property to enable them. This enables out-of-the-box compatibility with web-based MCP connectors such as **claude.ai**, which require OAuth 2.1 with Dynamic Client Registration over CORS.

- **CORS support with origin reflection.** An `OPTIONS` preflight to any handled path returns `204 No Content` with the following headers: All non-OPTIONS responses also include `Access-Control-Allow-Origin`, `Access-Control-Expose-Headers` and `Strict-Transport-Security`.
  - `Access-Control-Allow-Origin`: echo of the request `Origin` header, or `*` if missing.
  - `Access-Control-Allow-Methods: POST, GET, DELETE, OPTIONS`
  - `Access-Control-Allow-Headers: content-type, mcp-session-id, mcp-protocol-version, authorization, accept`
  - `Access-Control-Expose-Headers: mcp-session-id`
  - `Access-Control-Max-Age: 86400`
  - `Strict-Transport-Security: max-age=31536000`

- **401 Unauthorized with `WWW-Authenticate`.** When `MCPOptions.AuthenticationOptions.ApiKey` (or `CustomHeader`) is enabled and the request has no or wrong credentials, the server responds with `401` and a header of the form: `Bearer realm="MCP", resource_metadata="https://<host>/.well-known/oauth-protected-resource"`

- **OAuth 2.1 discovery and flow endpoints.** The following endpoints are served on the same HTTP server as `/mcp`, supporting PKCE (S256), authorization-code and refresh-token grants, and Dynamic Client Registration: Path Spec Behavior `GET /.well-known/oauth-authorization-server` RFC 8414 JSON authorization server metadata. Advertises PKCE (S256), `authorization_code` + `refresh_token` grants, public-client + `client_secret_basic` auth methods, dynamic registration at `/oauth/register`, and the `mcp` scope. `GET /.well-known/oauth-protected-resource` RFC 9728 JSON describing the MCP endpoint as a protected resource and pointing at this server as the authorization server. `POST /oauth/register` RFC 7591 (DCR) Accepts a JSON client registration body (`client_name`, `redirect_uris`). Issues a generated `client_id` (no `client_secret` — public client). Returns `201` with the registered client information response. `GET /oauth/authorize` RFC 6749 + RFC 7636 Renders an HTML consent page. Required query params: `client_id`, `redirect_uri`, `response_type=code`, `code_challenge`, `code_challenge_method=S256`, `state`, `scope`. `POST /oauth/authorize` RFC 6749 Processes the consent form. The user must enter the **same value as `MCPOptions.AuthenticationOptions.ApiKey.Value`** to approve. On approve, redirects to `redirect_uri` with `?code=...&state=...`. On deny or wrong key, redirects with `?error=access_denied&state=...` or re-renders the form. `POST /oauth/token` RFC 6749 + RFC 7636 Form-encoded body. Supports `grant_type=authorization_code` (validates PKCE: `BASE64URL(SHA256(code_verifier)) == code_challenge`) and `grant_type=refresh_token`. Issues a 1-hour bearer access token plus a refresh token. Auth codes expire after 60 seconds and are single-use.

- **Bearer token validation extended.** When `MCPOptions.AuthenticationOptions.ApiKey.Enabled` is `True`, the `Authorization: Bearer <X>` header on `/mcp` requests is accepted if `<X>` matches **either** the configured static `ApiKey.Value`, **or** a currently-valid OAuth-issued access token (issued via the flow above).

- **In-memory storage.** OAuth clients, codes and tokens are kept in memory only. They are lost on server restart.

- **Override via `OnMCPHTTPRequest`.** Handlers wired to `OnMCPHTTPRequest` can short-circuit any of the above behaviors by setting `Handled := True`.

### Running over stdio (TsgcAI_MCP_Server_Stdio)

Besides the HTTP transports, the MCP server engine can also run over the **stdio** transport. The **TsgcAI_MCP_Server_Stdio** host wraps the same `TsgcAI_MCP_Server` engine, reads newline-delimited JSON-RPC messages from standard input and writes responses to standard output (UTF-8). This is the transport used by local AI agents such as **Claude Code**, which spawn the server as a child process. No HTTP server, port or TLS configuration is required.

Register tools, prompts and resources on **TsgcAI_MCP_Server_Stdio.MCPServer** exactly as on the HTTP component, then call **Run** to start processing messages. Standard output is the protocol channel, so send any logging to standard error instead.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSMCPServerEndpoint_Options EndpointOptions { get; set; }` | [TsgcWSMCPServerEndpoint_Options](../types/TsgcWSMCPServerEndpoint_Options.md) | HTTP endpoint (path) that receives MCP JSON-RPC traffic; defaults to `/mcp`. |
| `int ListenersCount { get; }` | `int` | Number of `subscriptions/listen` streams currently open. |
| `TsgcAI_MCP_Server_Options MCPOptions { get; set; }` | [TsgcAI_MCP_Server_Options](../types/TsgcAI_MCP_Server_Options.md) | Core MCP server settings: ServerInfo, SessionTimeout, authentication policies and the MCP 2026-07-28 options. |
| `TsgcAI_MCP_Server MCPServer { get; }` | [TsgcAI_MCP_Server](../types/TsgcAI_MCP_Server.md) | |
| `TsgcAI_MCP_PromptsList Prompts { get; }` | [TsgcAI_MCP_PromptsList](../types/TsgcAI_MCP_PromptsList.md) | |
| `TsgcAI_MCP_ResourceTemplatesList ResourceTemplates { get; }` | [TsgcAI_MCP_ResourceTemplatesList](../types/TsgcAI_MCP_ResourceTemplatesList.md) | |
| `TsgcAI_MCP_ResourcesList Resources { get; }` | [TsgcAI_MCP_ResourcesList](../types/TsgcAI_MCP_ResourcesList.md) | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | HTTP server instance that hosts the MCP endpoint (TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI). |
| `int TasksCount { get; }` | `int` | Number of tasks of the MCP tasks extension stored by the server. |
| `TsgcAI_MCP_ToolsList Tools { get; }` | [TsgcAI_MCP_ToolsList](../types/TsgcAI_MCP_ToolsList.md) | |
| `TsgcWSMCPServerTransport_Options TransportOptions { get; }` | [TsgcWSMCPServerTransport_Options](../types/TsgcWSMCPServerTransport_Options.md) | Enable/disable the HTTP and HTTP Streamable transports exposed by the server. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnMCPCancelled` | [TsgcAI_MCP_Server_OnCancelledEvent](../types/TsgcAI_MCP_Server_OnCancelledEvent.md) | |
| `OnMCPCompletionComplete` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) | |
| `OnMCPException` | [TsgcMCPServerOnExceptionEvent](../types/TsgcMCPServerOnExceptionEvent.md) | Invoked when an unhandled exception reaches the server; allows overriding the HTTP response code. |
| `OnMCPHTTPRequest` | [TsgcMCPServerOnHTTPRequestEvent](../types/TsgcMCPServerOnHTTPRequestEvent.md) | Fires when an HTTP request reaches the MCP endpoint; set `Handled := True` to supply a custom response. |
| `OnMCPHTTPResponse` | [TsgcMCPServerOnHTTPResponseEvent](../types/TsgcMCPServerOnHTTPResponseEvent.md) | Fires after the HTTP response has been serialized; use it to add headers or log the exchange. |
| `OnMCPInitialize` | [TsgcAI_MCP_Server_OnInitializeEvent](../types/TsgcAI_MCP_Server_OnInitializeEvent.md) | Fired during the MCP handshake so server capabilities and ServerInfo can be customised per session. |
| `OnMCPLoggingSetLevel` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](../types/TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) | |
| `OnMCPProgress` | [TsgcAI_MCP_Server_OnProgressEvent](../types/TsgcAI_MCP_Server_OnProgressEvent.md) | |
| `OnMCPRequestPrompt` | [TsgcAI_MCP_Server_OnRequestPromptEvent](../types/TsgcAI_MCP_Server_OnRequestPromptEvent.md) | Raised when a client issues `prompts/get`; fill the messages returned for that prompt template. |
| `OnMCPRequestResource` | [TsgcAI_MCP_Server_OnRequestResourceEvent](../types/TsgcAI_MCP_Server_OnRequestResourceEvent.md) | Raised when a client issues `resources/read`; stream the resource content back to the caller. |
| `OnMCPRequestResourceTemplatesList` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](../types/TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) | |
| `OnMCPRequestTool` | [TsgcAI_MCP_Server_OnRequestToolEvent](../types/TsgcAI_MCP_Server_OnRequestToolEvent.md) | Raised when a client issues `tools/call`; populate the response with the tool’s result. |
| `OnMCPResourceSubscribe` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) | |
| `OnMCPResourceUnsubscribe` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) | |
| `OnMCPResponseElicitationCreate` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) | Receives the client’s reply to **RequestElicitationCreate** with the elicited values. |
| `OnMCPResponseRootsList` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](../types/TsgcAI_MCP_Server_OnResponseRootsListEvent.md) | Receives the client’s reply to **RequestRootsList**, exposing the shared roots. |
| `OnMCPResponseSamplingCreateMessage` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) | Receives the client’s reply to **RequestSamplingCreateMessage** with the generated message. |
| `OnMCPSessionEnd` | [TsgcAI_MCP_Server_OnSessionEndEvent](../types/TsgcAI_MCP_Server_OnSessionEndEvent.md) | Triggered when a session is closed or expires through SessionTimeout. |
| `OnMCPSessionNew` | [TsgcAI_MCP_Server_OnSessionNewEvent](../types/TsgcAI_MCP_Server_OnSessionNewEvent.md) | Raised every time a new MCP session is created. |
| `OnMCPTaskCancel` | [TsgcAI_MCP_Server_OnTaskCancelEvent](../types/TsgcAI_MCP_Server_OnTaskCancelEvent.md) | Raised when a client cancels a task with `tasks/cancel`. |
| `OnMCPTaskUpdate` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](../types/TsgcAI_MCP_Server_OnTaskUpdateEvent.md) | Raised when a client sends the requested input of a task with `tasks/update`. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void CheckClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `void` | Raises the error -32021 when the client of the request did not declare a capability. |
| `void CloseSubscriptions()` | `void` | Gracefully closes every open `subscriptions/listen` stream. |
| `TsgcAI_MCP_Task CreateTask(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Response aResponse)` | [TsgcAI_MCP_Task](../types/TsgcAI_MCP_Task.md) | Turns the current `tools/call` into a background task of the MCP tasks extension. |
| `void Dispose()` | `void` | |
| `bool HasClientCapability(TsgcAI_MCP_Session aSession, string aCapability)` | `bool` | Returns True when the client of the request declared a capability. |
| `void NotifySubscriptions(string aMethod, string aUri)` | `void` | Sends a notification to every open subscription that watches it. |
| `void OnMCPRequestNotificationEvent(object Sender, TsgcAI_MCP_Session aSession, string aText)` | `void` | |
| `void OnMCPSubscriptionsListenEvent(object Sender, TsgcAI_MCP_Session aSession, TsgcAI_MCP_Server_Listener aListener)` | `void` | |
| `void OnMCPTaskCancelEvent(object Sender, TsgcAI_MCP_Task aTask)` | `void` | |
| `void OnMCPTaskUpdateEvent(object Sender, TsgcAI_MCP_Task aTask, string aInputResponses)` | `void` | |
| `bool RequestElicitationCreate(string aSessionId, TsgcAI_MCP_Request_ElicitationCreate aRequest)` | `bool` | Sends an `elicitation/create` request asking the client to collect structured input from the user. |
| `bool RequestRootsList(string aSessionId)` | `bool` | Sends a `roots/list` request to the MCP client identified by the session. |
| `bool RequestSamplingCreateMessage(string aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage aRequest)` | `bool` | Sends a `sampling/createMessage` request so the client’s LLM can produce a completion. |
| `void SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` | Sends a `notifications/message` log entry to every session whose logging level allows it. |
| `void SendLogMessage(TsgcAI_MCP_Session aSession, TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData)` | `void` | Sends a `notifications/message` log entry to every session whose logging level allows it. |
| `void SendNotificationProgress(TsgcAI_MCP_Session aSession, string aProgressToken, double aProgress, double aTotal, string aMessage)` | `void` | Sends a `notifications/progress` notification for the request being processed. |
| `void SendNotificationPromptsListChanged()` | `void` | Broadcasts `notifications/prompts/list_changed` so clients refresh their prompt catalogue. |
| `void SendNotificationResourcesListChanged()` | `void` | Broadcasts `notifications/resources/list_changed` so clients refresh their resource catalogue. |
| `void SendNotificationResourcesUpdated(string aUri)` | `void` | Notifies subscribed clients that a specific resource URI has been updated. |
| `void SendNotificationToolsListChanged()` | `void` | Broadcasts `notifications/tools/list_changed` so clients refresh their tool catalogue. |

## Method details

### CheckClientCapability

Raises the error -32021 when the client of the request did not declare a capability.

```csharp
void CheckClientCapability(TsgcAI_MCP_Session aSession, string aCapability);
```

**Remarks**

Calls **HasClientCapability** and, when it returns False, raises a **TsgcAI_MCP_Exception** with the code -32021 (Missing required client capability). Raised inside a request handler, the exception is sent to the client as the JSON-RPC error of the request. See Protocol Versions.

### CloseSubscriptions

Gracefully closes every open `subscriptions/listen` stream.

```csharp
void CloseSubscriptions();
```

**Remarks**

Every subscription opened by a 2026-07-28 client receives its final response and the stream is closed, so the client knows the subscription ended on purpose. The method waits up to 3 seconds for the streams to finish. Call it before setting **Server.Active** to False; the component destructor calls it too. See Subscriptions.

### CreateTask

Turns the current `tools/call` into a background task of the MCP tasks extension.

```csharp
TsgcAI_MCP_Task CreateTask(TsgcAI_MCP_Session aSession, TsgcAI_MCP_Response aResponse);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Session of the current request, as received in **OnMCPRequestTool**. |
| `aResponse` | `TsgcAI_MCP_Response` | Response of the current request. When a task is created, the response is sent as a task handle (`resultType` `task`). |

**Remarks**

Call it inside **OnMCPRequestTool**. When it returns a task, start the work in a background thread, exit the handler and finish the task later with **Complete** or **Fail**. The task object is owned by the server, do not free it. When it returns `nil`, fill the response synchronously as usual. See Tasks.

### HasClientCapability

Returns True when the client of the request declared a capability.

```csharp
bool HasClientCapability(TsgcAI_MCP_Session aSession, string aCapability);
```

**Remarks**

For a 2026-07-28 request the capability is looked up in the client capabilities sent in `params._meta`, so any key can be checked (for example `elicitation`, `sampling` or `roots`). For a legacy session the capabilities negotiated by `initialize` are used and the supported values are `elicitation`, `sampling` and `roots`. Returns False when aSession is nil. See Protocol Versions.

### NotifySubscriptions

Sends a notification to every open subscription that watches it.

```csharp
void NotifySubscriptions(string aMethod, string aUri);
```

**Remarks**

aMethod is the notification method, for example `notifications/tools/list_changed` or `notifications/resources/updated`. aUri is only used by `notifications/resources/updated`: the notification is delivered only to the subscriptions that include that URI.

The notification is written on the open `subscriptions/listen` streams of 2026-07-28 clients. The SendNotification* methods call it for you, so use it when you need to choose the method at runtime. See Subscriptions.

### RequestElicitationCreate

Sends an `elicitation/create` request asking the client to collect structured input from the user.

```csharp
bool RequestElicitationCreate(string aSessionId, TsgcAI_MCP_Request_ElicitationCreate aRequest);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `string` | Identifier of the target MCP session. |
| `aRequest` | `TsgcAI_MCP_Request_ElicitationCreate` | Request object carrying the prompt `Message` shown to the user and the JSON `RequestedSchema` that describes the expected input. |

**Returns:** Returns `True` when the request has been written to the client connection; `False` when the session is unknown or offline. (`bool`)

**Remarks**

Triggers an `elicitation/create` exchange so the client can open a UI, collect values matching the supplied JSON schema, and return them back to the server. The outcome is delivered asynchronously through **OnMCPResponseElicitationCreate**, where the `Action` field reports whether the user submitted (`accept`), skipped (`decline`) or cancelled the dialog. Use it to ask for missing arguments before completing a tool call.

### RequestRootsList

Sends a `roots/list` request to the MCP client identified by the session.

```csharp
bool RequestRootsList(string aSessionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `string` | Identifier of the target MCP session, typically the value carried by the `Mcp-Session-Id` header. |

**Returns:** Returns `True` when the session exists and the request was dispatched over its streaming connection; `False` when the session is unknown or idle. (`bool`)

**Remarks**

Issues a server-initiated `roots/list` JSON-RPC call to the client bound to the specified session. The reply is returned asynchronously through **OnMCPResponseRootsList**. Because the request flows client-bound, the transport must support streaming: enable **TransportOptions.HttpStreamable** (or keep an SSE connection open) so the session actually has an active connection to write on.

### RequestSamplingCreateMessage

Sends a `sampling/createMessage` request so the client’s LLM can produce a completion.

```csharp
bool RequestSamplingCreateMessage(string aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage aRequest);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `string` | Identifier of the target MCP session the sampling request is sent to. |
| `aRequest` | `TsgcAI_MCP_Request_SamplingCreateMessage` | Populated request object carrying the messages, model preferences, system prompt and sampling parameters. |

**Returns:** Returns `True` when the request has been written to the client connection; `False` when the session is unknown or offline. (`bool`)

**Remarks**

Asks the MCP client to run a sampling turn on its LLM and return the generated message. The call is asynchronous; listen on **OnMCPResponseSamplingCreateMessage** to receive the content, role, stop reason, and model reported by the client. The client may prompt the user for approval before honouring the request, and may deny it entirely — always treat the response as best-effort.

### SendLogMessage

Sends a `notifications/message` log entry to every session whose logging level allows it.

```csharp
void SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData);
void SendLogMessage(TsgcAI_MCP_Session aSession, TsgcAI_MCP_LoggingLevel aLevel, string aLogger, string aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Second overload only. Session of the request being processed; the log entry is related to that request. |
| `aLevel` | `TsgcAI_MCP_LoggingLevel` | RFC 5424 severity of the entry (`debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency`). |
| `aLogger` | `string` | Optional logger name identifying the component that produced the message. |
| `aData` | `string` | Free-form payload (plain text or JSON) delivered to the client as the message body. |

**Remarks**

Fans out a `notifications/message` entry to every open session whose current logging level (set by the client through `logging/setLevel`) is at or below aLevel. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`; short-lived HTTP clients do not receive asynchronous logs. Sessions that opted into a higher severity threshold will silently discard lower-priority entries.

The overload with aSession sends the entry for the request being processed. For a 2026-07-28 request, which has no session, the entry is streamed in the response of that same request, and only when the client asked for logs with `logLevel` in the request `_meta` and aLevel is equal to or higher than that level. For a legacy session it behaves like the first overload. See Logging and Progress.

### SendNotificationProgress

Sends a `notifications/progress` notification for the request being processed.

```csharp
void SendNotificationProgress(TsgcAI_MCP_Session aSession, string aProgressToken, double aProgress, double aTotal, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Session of the current request, as received in the request event. |
| `aProgressToken` | `string` | Progress token sent by the client, available in `aRequest.ProgressToken`. |
| `aProgress` | `double` | Current progress value. |
| `aTotal` | `double` | Total value, if known. |
| `aMessage` | `string` | Optional human readable message. |

**Remarks**

For a 2026-07-28 request the notification is streamed in the response of the same request (Server-Sent Events over HTTP when the client accepts `text/event-stream`), and only when the request contains a progress token. For legacy sessions it is delivered through the session streams as before. See Logging and Progress.

### SendNotificationPromptsListChanged

Broadcasts `notifications/prompts/list_changed` so clients refresh their prompt catalogue.

```csharp
void SendNotificationPromptsListChanged();
```

**Remarks**

Sends `notifications/prompts/list_changed` to every connected streaming session so clients re-issue `prompts/list` and learn about prompts added, removed or renamed on the server. Call it after mutating the **Prompts** catalogue. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`.

### SendNotificationResourcesListChanged

Broadcasts `notifications/resources/list_changed` so clients refresh their resource catalogue.

```csharp
void SendNotificationResourcesListChanged();
```

**Remarks**

Pushes `notifications/resources/list_changed` to every connected streaming session so clients re-issue `resources/list` and pick up resources that have been added, removed or re-described. Call it after mutating the **Resources** or **ResourceTemplates** catalogues. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`. For per-URI content changes use **SendNotificationResourcesUpdated** instead.

### SendNotificationResourcesUpdated

Notifies subscribed clients that a specific resource URI has been updated.

```csharp
void SendNotificationResourcesUpdated(string aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `string` | URI of the resource whose contents changed (for example `metrics://deployments`). |

**Remarks**

Sends `notifications/resources/updated` to every session that previously called `resources/subscribe` with this URI. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`. Use it whenever the underlying data source changes so subscribed clients can re-read the resource with `resources/read`.

### SendNotificationToolsListChanged

Broadcasts `notifications/tools/list_changed` so clients refresh their tool catalogue.

```csharp
void SendNotificationToolsListChanged();
```

**Remarks**

Pushes a `notifications/tools/list_changed` message to every session that has an open streaming connection, so the client re-issues `tools/list` and refreshes its view of the registered tools. Call it after mutating the **Tools** catalogue at runtime (for example following `Tools.AddTool`, `Tools.Delete` or a configuration reload). The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`; pure short-lived HTTP clients will learn of the change on their next poll.


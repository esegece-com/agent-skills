# TsgcWSAPIServer_MCP

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

- **OAuth 2.1 discovery and flow endpoints.** The following endpoints are served on the same HTTP server as `/mcp`, supporting PKCE (S256), authorization-code and refresh-token grants, and Dynamic Client Registration:

| Path | Spec | Behavior |
| --- | --- | --- |
| `GET /.well-known/oauth-authorization-server` | RFC 8414 | JSON authorization server metadata. Advertises PKCE (S256), `authorization_code` + `refresh_token` grants, public-client + `client_secret_basic` auth methods, dynamic registration at `/oauth/register`, and the `mcp` scope. |
| `GET /.well-known/oauth-protected-resource` | RFC 9728 | JSON describing the MCP endpoint as a protected resource and pointing at this server as the authorization server. |
| `POST /oauth/register` | RFC 7591 (DCR) | Accepts a JSON client registration body (`client_name`, `redirect_uris`). Issues a generated `client_id` (no `client_secret` — public client). Returns `201` with the registered client information response. |
| `GET /oauth/authorize` | RFC 6749 + RFC 7636 | Renders an HTML consent page. Required query params: `client_id`, `redirect_uri`, `response_type=code`, `code_challenge`, `code_challenge_method=S256`, `state`, `scope`. |
| `POST /oauth/authorize` | RFC 6749 | Processes the consent form. The user must enter the **same value as `MCPOptions.AuthenticationOptions.ApiKey.Value`** to approve. On approve, redirects to `redirect_uri` with `?code=...&state=...`. On deny or wrong key, redirects with `?error=access_denied&state=...` or re-renders the form. |
| `POST /oauth/token` | RFC 6749 + RFC 7636 | Form-encoded body. Supports `grant_type=authorization_code` (validates PKCE: `BASE64URL(SHA256(code_verifier)) == code_challenge`) and `grant_type=refresh_token`. Issues a 1-hour bearer access token plus a refresh token. Auth codes expire after 60 seconds and are single-use. |

- **Bearer token validation extended.** When `MCPOptions.AuthenticationOptions.ApiKey.Enabled` is `True`, the `Authorization: Bearer <X>` header on `/mcp` requests is accepted if `<X>` matches **either** the configured static `ApiKey.Value`, **or** a currently-valid OAuth-issued access token (issued via the flow above).

- **In-memory storage.** OAuth clients, codes and tokens are kept in memory only. They are lost on server restart.

- **Override via `OnMCPHTTPRequest`.** Handlers wired to `OnMCPHTTPRequest` can short-circuit any of the above behaviors by setting `Handled := True`.

### Running over stdio (TsgcAI_MCP_Server_Stdio)

Besides the HTTP transports, the MCP server engine can also run over the **stdio** transport. The **TsgcAI_MCP_Server_Stdio** host wraps the same `TsgcAI_MCP_Server` engine, reads newline-delimited JSON-RPC messages from standard input and writes responses to standard output (UTF-8). This is the transport used by local AI agents such as **Claude Code**, which spawn the server as a child process. No HTTP server, port or TLS configuration is required.

Register tools, prompts and resources on **TsgcAI_MCP_Server_Stdio.MCPServer** exactly as on the HTTP component, then call **Run** to start processing messages. Standard output is the protocol channel, so send any logging to standard error instead.

```pascal
var
  oServer: TsgcAI_MCP_Server_Stdio;
  oTool: TsgcAI_MCP_Tool;
begin
  oServer := TsgcAI_MCP_Server_Stdio.Create(nil);
  try
    oServer.ServerInfo.Name := 'MyDelphiServer';
    oServer.ServerInfo.Version := '1.0';

    oTool := oServer.MCPServer.Tools.AddTool('add', 'Adds two numbers');
    oTool.InputSchema.Properties.AddProperty('a', True, aimcpjtNumber);
    oTool.InputSchema.Properties.AddProperty('b', True, aimcpjtNumber);

    oServer.MCPServer.OnMCPRequestTool := OnRequestTool;

    oServer.Run; // reads stdin, writes stdout, blocks until EOF
  finally
    oServer.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `MCPServer: TsgcAI_MCP_Server` | [TsgcAI_MCP_Server](../types/TsgcAI_MCP_Server.md) | `__property TsgcAI_MCP_Server * MCPServer;` |  |
| `MCPOptions: TsgcAI_MCP_Server_Options` | [TsgcAI_MCP_Server_Options](../types/TsgcAI_MCP_Server_Options.md) | `__property TsgcAI_MCP_Server_Options * MCPOptions;` | Core MCP server settings: ServerInfo, SessionTimeout, authentication policies and the MCP 2026-07-28 options. |
| `EndpointOptions: TsgcWSMCPServerEndpoint_Options` | [TsgcWSMCPServerEndpoint_Options](../types/TsgcWSMCPServerEndpoint_Options.md) | `__property TsgcWSMCPServerEndpoint_Options * EndpointOptions;` | HTTP endpoint (path) that receives MCP JSON-RPC traffic; defaults to `/mcp`. |
| `TransportOptions: TsgcWSMCPServerTransport_Options` | [TsgcWSMCPServerTransport_Options](../types/TsgcWSMCPServerTransport_Options.md) | `__property TsgcWSMCPServerTransport_Options * TransportOptions;` | Enable/disable the HTTP and HTTP Streamable transports exposed by the server. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | HTTP server instance that hosts the MCP endpoint (TsgcWebSocketHTTP_Server or TsgcWebSocketServer_HTTPAPI). |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Returns the current version string of the sgcWebSockets library. |
| `Tools: TsgcAI_MCP_ToolsList (read-only)` | [TsgcAI_MCP_ToolsList](../types/TsgcAI_MCP_ToolsList.md) | `__property TsgcAI_MCP_ToolsList * Tools /* read-only */;` |  |
| `Prompts: TsgcAI_MCP_PromptsList (read-only)` | [TsgcAI_MCP_PromptsList](../types/TsgcAI_MCP_PromptsList.md) | `__property TsgcAI_MCP_PromptsList * Prompts /* read-only */;` |  |
| `Resources: TsgcAI_MCP_ResourcesList (read-only)` | [TsgcAI_MCP_ResourcesList](../types/TsgcAI_MCP_ResourcesList.md) | `__property TsgcAI_MCP_ResourcesList * Resources /* read-only */;` |  |
| `ResourceTemplates: TsgcAI_MCP_ResourceTemplatesList (read-only)` | [TsgcAI_MCP_ResourceTemplatesList](../types/TsgcAI_MCP_ResourceTemplatesList.md) | `__property TsgcAI_MCP_ResourceTemplatesList * ResourceTemplates /* read-only */;` |  |
| `ListenersCount: Integer (read-only)` | `Integer` | `__property int ListenersCount /* read-only */;` | Number of `subscriptions/listen` streams currently open. |
| `TasksCount: Integer (read-only)` | `Integer` | `__property int TasksCount /* read-only */;` | Number of tasks of the MCP tasks extension stored by the server. |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnMCPException: TsgcMCPServerOnExceptionEvent` | [TsgcMCPServerOnExceptionEvent](../types/TsgcMCPServerOnExceptionEvent.md) | `__property TsgcMCPServerOnExceptionEvent OnMCPException;` | Invoked when an unhandled exception reaches the server; allows overriding the HTTP response code. |
| `OnMCPInitialize: TsgcAI_MCP_Server_OnInitializeEvent` | [TsgcAI_MCP_Server_OnInitializeEvent](../types/TsgcAI_MCP_Server_OnInitializeEvent.md) | `__property TsgcAI_MCP_Server_OnInitializeEvent OnMCPInitialize;` | Fired during the MCP handshake so server capabilities and ServerInfo can be customised per session. |
| `OnMCPSessionNew: TsgcAI_MCP_Server_OnSessionNewEvent` | [TsgcAI_MCP_Server_OnSessionNewEvent](../types/TsgcAI_MCP_Server_OnSessionNewEvent.md) | `__property TsgcAI_MCP_Server_OnSessionNewEvent OnMCPSessionNew;` | Raised every time a new MCP session is created. |
| `OnMCPSessionEnd: TsgcAI_MCP_Server_OnSessionEndEvent` | [TsgcAI_MCP_Server_OnSessionEndEvent](../types/TsgcAI_MCP_Server_OnSessionEndEvent.md) | `__property TsgcAI_MCP_Server_OnSessionEndEvent OnMCPSessionEnd;` | Triggered when a session is closed or expires through SessionTimeout. |
| `OnMCPRequestTool: TsgcAI_MCP_Server_OnRequestToolEvent` | [TsgcAI_MCP_Server_OnRequestToolEvent](../types/TsgcAI_MCP_Server_OnRequestToolEvent.md) | `__property TsgcAI_MCP_Server_OnRequestToolEvent OnMCPRequestTool;` | Raised when a client issues `tools/call`; populate the response with the tool’s result. |
| `OnMCPRequestPrompt: TsgcAI_MCP_Server_OnRequestPromptEvent` | [TsgcAI_MCP_Server_OnRequestPromptEvent](../types/TsgcAI_MCP_Server_OnRequestPromptEvent.md) | `__property TsgcAI_MCP_Server_OnRequestPromptEvent OnMCPRequestPrompt;` | Raised when a client issues `prompts/get`; fill the messages returned for that prompt template. |
| `OnMCPRequestResource: TsgcAI_MCP_Server_OnRequestResourceEvent` | [TsgcAI_MCP_Server_OnRequestResourceEvent](../types/TsgcAI_MCP_Server_OnRequestResourceEvent.md) | `__property TsgcAI_MCP_Server_OnRequestResourceEvent OnMCPRequestResource;` | Raised when a client issues `resources/read`; stream the resource content back to the caller. |
| `OnMCPResponseRootsList: TsgcAI_MCP_Server_OnResponseRootsListEvent` | [TsgcAI_MCP_Server_OnResponseRootsListEvent](../types/TsgcAI_MCP_Server_OnResponseRootsListEvent.md) | `__property TsgcAI_MCP_Server_OnResponseRootsListEvent OnMCPResponseRootsList;` | Receives the client’s reply to **RequestRootsList**, exposing the shared roots. |
| `OnMCPResponseSamplingCreateMessage: TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent.md) | `__property TsgcAI_MCP_Server_OnResponseSamplingCreateMessageEvent OnMCPResponseSamplingCreateMessage;` | Receives the client’s reply to **RequestSamplingCreateMessage** with the generated message. |
| `OnMCPResponseElicitationCreate: TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent` | [TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent](../types/TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent.md) | `__property TsgcAI_MCP_Server_OnResponseElicitationCreateMessageEvent OnMCPResponseElicitationCreate;` | Receives the client’s reply to **RequestElicitationCreate** with the elicited values. |
| `OnMCPTaskCancel: TsgcAI_MCP_Server_OnTaskCancelEvent` | [TsgcAI_MCP_Server_OnTaskCancelEvent](../types/TsgcAI_MCP_Server_OnTaskCancelEvent.md) | `__property TsgcAI_MCP_Server_OnTaskCancelEvent OnMCPTaskCancel;` | Raised when a client cancels a task with `tasks/cancel`. |
| `OnMCPTaskUpdate: TsgcAI_MCP_Server_OnTaskUpdateEvent` | [TsgcAI_MCP_Server_OnTaskUpdateEvent](../types/TsgcAI_MCP_Server_OnTaskUpdateEvent.md) | `__property TsgcAI_MCP_Server_OnTaskUpdateEvent OnMCPTaskUpdate;` | Raised when a client sends the requested input of a task with `tasks/update`. |
| `OnMCPHTTPRequest: TsgcMCPServerOnHTTPRequestEvent` | [TsgcMCPServerOnHTTPRequestEvent](../types/TsgcMCPServerOnHTTPRequestEvent.md) | `__property TsgcMCPServerOnHTTPRequestEvent OnMCPHTTPRequest;` | Fires when an HTTP request reaches the MCP endpoint; set `Handled := True` to supply a custom response. |
| `OnMCPHTTPResponse: TsgcMCPServerOnHTTPResponseEvent` | [TsgcMCPServerOnHTTPResponseEvent](../types/TsgcMCPServerOnHTTPResponseEvent.md) | `__property TsgcMCPServerOnHTTPResponseEvent OnMCPHTTPResponse;` | Fires after the HTTP response has been serialized; use it to add headers or log the exchange. |
| `OnMCPRequestResourceTemplatesList: TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent` | [TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent](../types/TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent.md) | `__property TsgcAI_MCP_Server_OnRequestResourceTemplatesListEvent OnMCPRequestResourceTemplatesList;` |  |
| `OnMCPResourceSubscribe: TsgcAI_MCP_Server_OnResourceSubscribeEvent` | [TsgcAI_MCP_Server_OnResourceSubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceSubscribeEvent.md) | `__property TsgcAI_MCP_Server_OnResourceSubscribeEvent OnMCPResourceSubscribe;` |  |
| `OnMCPResourceUnsubscribe: TsgcAI_MCP_Server_OnResourceUnsubscribeEvent` | [TsgcAI_MCP_Server_OnResourceUnsubscribeEvent](../types/TsgcAI_MCP_Server_OnResourceUnsubscribeEvent.md) | `__property TsgcAI_MCP_Server_OnResourceUnsubscribeEvent OnMCPResourceUnsubscribe;` |  |
| `OnMCPLoggingSetLevel: TsgcAI_MCP_Server_OnLoggingSetLevelEvent` | [TsgcAI_MCP_Server_OnLoggingSetLevelEvent](../types/TsgcAI_MCP_Server_OnLoggingSetLevelEvent.md) | `__property TsgcAI_MCP_Server_OnLoggingSetLevelEvent OnMCPLoggingSetLevel;` |  |
| `OnMCPCompletionComplete: TsgcAI_MCP_Server_OnCompletionCompleteEvent` | [TsgcAI_MCP_Server_OnCompletionCompleteEvent](../types/TsgcAI_MCP_Server_OnCompletionCompleteEvent.md) | `__property TsgcAI_MCP_Server_OnCompletionCompleteEvent OnMCPCompletionComplete;` |  |
| `OnMCPProgress: TsgcAI_MCP_Server_OnProgressEvent` | [TsgcAI_MCP_Server_OnProgressEvent](../types/TsgcAI_MCP_Server_OnProgressEvent.md) | `__property TsgcAI_MCP_Server_OnProgressEvent OnMCPProgress;` |  |
| `OnMCPCancelled: TsgcAI_MCP_Server_OnCancelledEvent` | [TsgcAI_MCP_Server_OnCancelledEvent](../types/TsgcAI_MCP_Server_OnCancelledEvent.md) | `__property TsgcAI_MCP_Server_OnCancelledEvent OnMCPCancelled;` |  |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function RequestRootsList(const aSessionId: string): Boolean;
function RequestSamplingCreateMessage(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_SamplingCreateMessage): Boolean;
function RequestElicitationCreate(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_ElicitationCreate): Boolean;
procedure SendNotificationToolsListChanged;
procedure SendNotificationPromptsListChanged;
procedure SendNotificationResourcesListChanged;
procedure SendNotificationResourcesUpdated(const aUri: string);
procedure SendLogMessage(aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendLogMessage(const aSession: TsgcAI_MCP_Session; aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendNotificationProgress(const aSession: TsgcAI_MCP_Session; const aProgressToken: string; aProgress, aTotal: Double; const aMessage: string = '');
procedure CloseSubscriptions;
function CreateTask(const aSession: TsgcAI_MCP_Session; const aResponse: TsgcAI_MCP_Response): TsgcAI_MCP_Task;
procedure NotifySubscriptions(const aMethod: string; const aUri: string = '');
function HasClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string): Boolean;
procedure CheckClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string);
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
bool __fastcall RequestRootsList(const UnicodeString aSessionId);
bool __fastcall RequestSamplingCreateMessage(const UnicodeString aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage * const aRequest);
bool __fastcall RequestElicitationCreate(const UnicodeString aSessionId, TsgcAI_MCP_Request_ElicitationCreate * const aRequest);
void __fastcall SendNotificationToolsListChanged();
void __fastcall SendNotificationPromptsListChanged();
void __fastcall SendNotificationResourcesListChanged();
void __fastcall SendNotificationResourcesUpdated(const UnicodeString aUri);
void __fastcall SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, const UnicodeString aLogger, const UnicodeString aData);
void __fastcall SendLogMessage(TsgcAI_MCP_Session * const aSession, TsgcAI_MCP_LoggingLevel aLevel, const UnicodeString aLogger, const UnicodeString aData);
void __fastcall SendNotificationProgress(TsgcAI_MCP_Session * const aSession, const UnicodeString aProgressToken, double aProgress, double aTotal, const UnicodeString aMessage = '');
void __fastcall CloseSubscriptions();
TsgcAI_MCP_Task * __fastcall CreateTask(TsgcAI_MCP_Session * const aSession, TsgcAI_MCP_Response * const aResponse);
void __fastcall NotifySubscriptions(const UnicodeString aMethod, const UnicodeString aUri = '');
bool __fastcall HasClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
void __fastcall CheckClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `RequestRootsList` | Sends a `roots/list` request to the MCP client identified by the session. |
| `RequestSamplingCreateMessage` | Sends a `sampling/createMessage` request so the client’s LLM can produce a completion. |
| `RequestElicitationCreate` | Sends an `elicitation/create` request asking the client to collect structured input from the user. |
| `SendNotificationToolsListChanged` | Broadcasts `notifications/tools/list_changed` so clients refresh their tool catalogue. |
| `SendNotificationPromptsListChanged` | Broadcasts `notifications/prompts/list_changed` so clients refresh their prompt catalogue. |
| `SendNotificationResourcesListChanged` | Broadcasts `notifications/resources/list_changed` so clients refresh their resource catalogue. |
| `SendNotificationResourcesUpdated` | Notifies subscribed clients that a specific resource URI has been updated. |
| `SendLogMessage` | Sends a `notifications/message` log entry to every session whose logging level allows it. |
| `SendNotificationProgress` | Sends a `notifications/progress` notification for the request being processed. |
| `CloseSubscriptions` | Gracefully closes every open `subscriptions/listen` stream. |
| `CreateTask` | Turns the current `tools/call` into a background task of the MCP tasks extension. |
| `NotifySubscriptions` | Sends a notification to every open subscription that watches it. |
| `HasClientCapability` | Returns True when the client of the request declared a capability. |
| `CheckClientCapability` | Raises the error -32021 when the client of the request did not declare a capability. |
| `KeepAlive` | Sends a keep-alive frame on the supplied connection to prevent idle disconnection. |

## Method details

### RequestRootsList

Sends a `roots/list` request to the MCP client identified by the session.

```pascal
function RequestRootsList(const aSessionId: string): Boolean;
```

```cpp
bool __fastcall RequestRootsList(const UnicodeString aSessionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `const string` | Identifier of the target MCP session, typically the value carried by the `Mcp-Session-Id` header. |

**Returns:** Returns `True` when the session exists and the request was dispatched over its streaming connection; `False` when the session is unknown or idle. (`Boolean`)

**Remarks**

Issues a server-initiated `roots/list` JSON-RPC call to the client bound to the specified session. The reply is returned asynchronously through **OnMCPResponseRootsList**. Because the request flows client-bound, the transport must support streaming: enable **TransportOptions.HttpStreamable** (or keep an SSE connection open) so the session actually has an active connection to write on.

**Example**

```pascal
if not MCPServer.RequestRootsList(SessionId) then
  MemoLog.Lines.Add('Session ' + SessionId + ' is not connected.');
```

### RequestSamplingCreateMessage

Sends a `sampling/createMessage` request so the client’s LLM can produce a completion.

```pascal
function RequestSamplingCreateMessage(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_SamplingCreateMessage): Boolean;
```

```cpp
bool __fastcall RequestSamplingCreateMessage(const UnicodeString aSessionId, TsgcAI_MCP_Request_SamplingCreateMessage * const aRequest);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `const string` | Identifier of the target MCP session the sampling request is sent to. |
| `aRequest` | `const TsgcAI_MCP_Request_SamplingCreateMessage` | Populated request object carrying the messages, model preferences, system prompt and sampling parameters. |

**Returns:** Returns `True` when the request has been written to the client connection; `False` when the session is unknown or offline. (`Boolean`)

**Remarks**

Asks the MCP client to run a sampling turn on its LLM and return the generated message. The call is asynchronous; listen on **OnMCPResponseSamplingCreateMessage** to receive the content, role, stop reason, and model reported by the client. The client may prompt the user for approval before honouring the request, and may deny it entirely — always treat the response as best-effort.

**Example**

```pascal
var
  oRequest: TsgcAI_MCP_Request_SamplingCreateMessage;
begin
  oRequest := TsgcAI_MCP_Request_SamplingCreateMessage.Create;
  try
    oRequest.Params.Messages.AddText('user', 'Summarise the latest deployment failures.');
    oRequest.Params.MaxTokens := 512;
    MCPServer.RequestSamplingCreateMessage(SessionId, oRequest);
  finally
    oRequest.Free;
  end;
end;
```

### RequestElicitationCreate

Sends an `elicitation/create` request asking the client to collect structured input from the user.

```pascal
function RequestElicitationCreate(const aSessionId: string; const aRequest: TsgcAI_MCP_Request_ElicitationCreate): Boolean;
```

```cpp
bool __fastcall RequestElicitationCreate(const UnicodeString aSessionId, TsgcAI_MCP_Request_ElicitationCreate * const aRequest);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSessionId` | `const string` | Identifier of the target MCP session. |
| `aRequest` | `const TsgcAI_MCP_Request_ElicitationCreate` | Request object carrying the prompt `Message` shown to the user and the JSON `RequestedSchema` that describes the expected input. |

**Returns:** Returns `True` when the request has been written to the client connection; `False` when the session is unknown or offline. (`Boolean`)

**Remarks**

Triggers an `elicitation/create` exchange so the client can open a UI, collect values matching the supplied JSON schema, and return them back to the server. The outcome is delivered asynchronously through **OnMCPResponseElicitationCreate**, where the `Action` field reports whether the user submitted (`accept`), skipped (`decline`) or cancelled the dialog. Use it to ask for missing arguments before completing a tool call.

**Example**

```pascal
var
  oRequest: TsgcAI_MCP_Request_ElicitationCreate;
begin
  oRequest := TsgcAI_MCP_Request_ElicitationCreate.Create;
  try
    oRequest.Params.Message := 'Please provide the deployment identifier.';
    oRequest.Params.RequestedSchema.Properties.AddProperty('deploymentId', True, aimcpjtString, 'CI/CD deployment id');
    MCPServer.RequestElicitationCreate(SessionId, oRequest);
  finally
    oRequest.Free;
  end;
end;
```

### SendNotificationToolsListChanged

Broadcasts `notifications/tools/list_changed` so clients refresh their tool catalogue.

```pascal
procedure SendNotificationToolsListChanged;
```

```cpp
void __fastcall SendNotificationToolsListChanged();
```

**Remarks**

Pushes a `notifications/tools/list_changed` message to every session that has an open streaming connection, so the client re-issues `tools/list` and refreshes its view of the registered tools. Call it after mutating the **Tools** catalogue at runtime (for example following `Tools.AddTool`, `Tools.Delete` or a configuration reload). The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`; pure short-lived HTTP clients will learn of the change on their next poll.

**Example**

```pascal
MCPServer.Tools.AddTool('ops.restart', 'Restart a deployment');
MCPServer.SendNotificationToolsListChanged;
```

### SendNotificationPromptsListChanged

Broadcasts `notifications/prompts/list_changed` so clients refresh their prompt catalogue.

```pascal
procedure SendNotificationPromptsListChanged;
```

```cpp
void __fastcall SendNotificationPromptsListChanged();
```

**Remarks**

Sends `notifications/prompts/list_changed` to every connected streaming session so clients re-issue `prompts/list` and learn about prompts added, removed or renamed on the server. Call it after mutating the **Prompts** catalogue. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`.

**Example**

```pascal
MCPServer.Prompts.AddPrompt('ops.plan-template', 'Guides the assistant through remediation steps');
MCPServer.SendNotificationPromptsListChanged;
```

### SendNotificationResourcesListChanged

Broadcasts `notifications/resources/list_changed` so clients refresh their resource catalogue.

```pascal
procedure SendNotificationResourcesListChanged;
```

```cpp
void __fastcall SendNotificationResourcesListChanged();
```

**Remarks**

Pushes `notifications/resources/list_changed` to every connected streaming session so clients re-issue `resources/list` and pick up resources that have been added, removed or re-described. Call it after mutating the **Resources** or **ResourceTemplates** catalogues. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`. For per-URI content changes use **SendNotificationResourcesUpdated** instead.

**Example**

```pascal
MCPServer.Resources.AddResource('metrics://deployments', 'DeploymentMetrics', 'Deployment metrics feed', 'Exposes failure counters', 'application/json');
MCPServer.SendNotificationResourcesListChanged;
```

### SendNotificationResourcesUpdated

Notifies subscribed clients that a specific resource URI has been updated.

```pascal
procedure SendNotificationResourcesUpdated(const aUri: string);
```

```cpp
void __fastcall SendNotificationResourcesUpdated(const UnicodeString aUri);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUri` | `const string` | URI of the resource whose contents changed (for example `metrics://deployments`). |

**Remarks**

Sends `notifications/resources/updated` to every session that previously called `resources/subscribe` with this URI. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`. Use it whenever the underlying data source changes so subscribed clients can re-read the resource with `resources/read`.

**Example**

```pascal
MCPServer.SendNotificationResourcesUpdated('metrics://deployments');
```

### SendLogMessage

Sends a `notifications/message` log entry to every session whose logging level allows it.

```pascal
procedure SendLogMessage(aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
procedure SendLogMessage(const aSession: TsgcAI_MCP_Session; aLevel: TsgcAI_MCP_LoggingLevel; const aLogger, aData: string);
```

```cpp
void __fastcall SendLogMessage(TsgcAI_MCP_LoggingLevel aLevel, const UnicodeString aLogger, const UnicodeString aData);
void __fastcall SendLogMessage(TsgcAI_MCP_Session * const aSession, TsgcAI_MCP_LoggingLevel aLevel, const UnicodeString aLogger, const UnicodeString aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Second overload only. Session of the request being processed; the log entry is related to that request. |
| `aLevel` | `TsgcAI_MCP_LoggingLevel` | RFC 5424 severity of the entry (`debug`, `info`, `notice`, `warning`, `error`, `critical`, `alert`, `emergency`). |
| `aLogger` | `const string` | Optional logger name identifying the component that produced the message. |
| `aData` | `const string` | Free-form payload (plain text or JSON) delivered to the client as the message body. |

**Remarks**

Fans out a `notifications/message` entry to every open session whose current logging level (set by the client through `logging/setLevel`) is at or below *aLevel*. The notification is only emitted when **TransportOptions.HttpStreamable.Enabled** is `True`; short-lived HTTP clients do not receive asynchronous logs. Sessions that opted into a higher severity threshold will silently discard lower-priority entries.

The overload with *aSession* sends the entry for the request being processed. For a 2026-07-28 request, which has no session, the entry is streamed in the response of that same request, and only when the client asked for logs with `logLevel` in the request `_meta` and *aLevel* is equal to or higher than that level. For a legacy session it behaves like the first overload. See Logging and Progress.

**Example**

```pascal
MCPServer.SendLogMessage(aimcpllInfo, 'ops', 'Deployment 42 rolled back successfully.');
// inside a request event, log for the current request only
MCPServer.SendLogMessage(aSession, aimcpllInfo, 'ops', 'Processing request');
```

### SendNotificationProgress

Sends a `notifications/progress` notification for the request being processed.

```pascal
procedure SendNotificationProgress(const aSession: TsgcAI_MCP_Session; const aProgressToken: string; aProgress, aTotal: Double; const aMessage: string = '');
```

```cpp
void __fastcall SendNotificationProgress(TsgcAI_MCP_Session * const aSession, const UnicodeString aProgressToken, double aProgress, double aTotal, const UnicodeString aMessage = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Session of the current request, as received in the request event. |
| `aProgressToken` | `const string` | Progress token sent by the client, available in `aRequest.ProgressToken`. |
| `aProgress` | `Double` | Current progress value. |
| `aTotal` | `Double` | Total value, if known. |
| `aMessage` | `const string` | Optional human readable message. |

**Remarks**

For a 2026-07-28 request the notification is streamed in the response of the same request (Server-Sent Events over HTTP when the client accepts `text/event-stream`), and only when the request contains a progress token. For legacy sessions it is delivered through the session streams as before. See Logging and Progress.

**Example**

```pascal
if aRequest.ProgressToken <> '' then
  MCPServer.SendNotificationProgress(aSession, aRequest.ProgressToken, 3, 10, 'Step 3 of 10');
```

### CloseSubscriptions

Gracefully closes every open `subscriptions/listen` stream.

```pascal
procedure CloseSubscriptions;
```

```cpp
void __fastcall CloseSubscriptions();
```

**Remarks**

Every subscription opened by a 2026-07-28 client receives its final response and the stream is closed, so the client knows the subscription ended on purpose. The method waits up to 3 seconds for the streams to finish. Call it before setting **Server.Active** to False; the component destructor calls it too. See Subscriptions.

**Example**

```pascal
MCPServer.CloseSubscriptions;
MCPServer.Server.Active := False;
```

### CreateTask

Turns the current `tools/call` into a background task of the MCP tasks extension.

```pascal
function CreateTask(const aSession: TsgcAI_MCP_Session; const aResponse: TsgcAI_MCP_Response): TsgcAI_MCP_Task;
```

```cpp
TsgcAI_MCP_Task * __fastcall CreateTask(TsgcAI_MCP_Session * const aSession, TsgcAI_MCP_Response * const aResponse);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSession` | `TsgcAI_MCP_Session` | Session of the current request, as received in **OnMCPRequestTool**. |
| `aResponse` | `TsgcAI_MCP_Response` | Response of the current request. When a task is created, the response is sent as a task handle (`resultType` `task`). |

**Remarks**

Call it inside **OnMCPRequestTool**. When it returns a task, start the work in a background thread, exit the handler and finish the task later with **Complete** or **Fail**. The task object is owned by the server, do not free it. When it returns `nil`, fill the response synchronously as usual. See Tasks.

**Example**

```pascal
oTask := MCPServer.CreateTask(aSession, aResponse);
if Assigned(oTask) then
  StartBackgroundJob(oTask) // calls oTask.Complete(...) when done
else
  aResponse.Result.Content.AddText(RunJobNow);
```

### NotifySubscriptions

Sends a notification to every open subscription that watches it.

```pascal
procedure NotifySubscriptions(const aMethod: string; const aUri: string = '');
```

```cpp
void __fastcall NotifySubscriptions(const UnicodeString aMethod, const UnicodeString aUri = '');
```

**Remarks**

*aMethod* is the notification method, for example `notifications/tools/list_changed` or `notifications/resources/updated`. *aUri* is only used by `notifications/resources/updated`: the notification is delivered only to the subscriptions that include that URI.

The notification is written on the open `subscriptions/listen` streams of 2026-07-28 clients. The SendNotification* methods call it for you, so use it when you need to choose the method at runtime. See Subscriptions.

**Example**

```pascal
MCPServer.NotifySubscriptions('notifications/resources/updated',
  'file:///readme.txt');
```

### HasClientCapability

Returns True when the client of the request declared a capability.

```pascal
function HasClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string): Boolean;
```

```cpp
bool __fastcall HasClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
```

**Remarks**

For a 2026-07-28 request the capability is looked up in the client capabilities sent in `params._meta`, so any key can be checked (for example `elicitation`, `sampling` or `roots`). For a legacy session the capabilities negotiated by `initialize` are used and the supported values are `elicitation`, `sampling` and `roots`. Returns False when *aSession* is nil. See Protocol Versions.

**Example**

```pascal
if MCPServer.HasClientCapability(aSession, 'roots') then
  aResponse.InputRequired.AddRoots('roots');
```

### CheckClientCapability

Raises the error -32021 when the client of the request did not declare a capability.

```pascal
procedure CheckClientCapability(const aSession: TsgcAI_MCP_Session; const aCapability: string);
```

```cpp
void __fastcall CheckClientCapability(TsgcAI_MCP_Session * const aSession, const UnicodeString aCapability);
```

**Remarks**

Calls **HasClientCapability** and, when it returns False, raises a **TsgcAI_MCP_Exception** with the code -32021 (Missing required client capability). Raised inside a request handler, the exception is sent to the client as the JSON-RPC error of the request. See Protocol Versions.

**Example**

```pascal
MCPServer.CheckClientCapability(aSession, 'sampling');
```

### KeepAlive

Sends a keep-alive frame on the supplied connection to prevent idle disconnection.

```pascal
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
```

```cpp
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aConnection` | `const TsgcWSConnection` | Target streaming connection (typically the one stored on `TsgcAI_MCP_Session.Connection`). |
| `aMessage` | `const string` | Optional payload to write alongside the keep-alive probe; pass an empty string to send a minimal frame. |

**Remarks**

Inherited helper from the API base class that writes a keep-alive probe on a long-lived transport so proxies and firewalls do not close the connection during idle periods. It is mainly relevant when **TransportOptions.HttpStreamable.Enabled** is `True` and the session maintains an open streaming channel (HTTP chunked transfer or Server-Sent Events). Call it periodically from a timer or after long server-side operations.

**Example**

```pascal
procedure TMainForm.TimerKeepAliveTimer(Sender: TObject);
var
  i: Integer;
  oSession: TsgcAI_MCP_Session;
begin
  for i := 0 to MCPServer.MCPOptions.SessionTimeout - 1 do ; // pseudocode
  oSession := MCPServer.MCPServer.Sessions.Items[0];
  if Assigned(oSession) and Assigned(oSession.Connection) then
    MCPServer.KeepAlive(oSession.Connection, '');
end;
```


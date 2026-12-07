# TsgcAIChat

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Provider: TsgcAIChatProvider` | [TsgcAIChatProvider](../types/TsgcAIChatProvider.md) | `__property TsgcAIChatProvider Provider;` | Selects the AI backend used by the component. |
| `ChatOptions: TsgcAIChatOptions` | [TsgcAIChatOptions](../types/TsgcAIChatOptions.md) | `__property TsgcAIChatOptions * ChatOptions;` | Connection and sampling options shared by every provider. |
| `MaxHistoryMessages: Integer` | `Integer` | `__property int MaxHistoryMessages;` | Maximum number of messages kept in the conversation history. |
| `SystemMessage: string` | `string` | `__property UnicodeString SystemMessage;` | Persistent system prompt applied to every chat request. |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` | TLS settings used by the HTTPS requests sent to the AI provider, including the OpenSSL API version. |
| `UserId: string` | `string` | `__property UnicodeString UserId;` | User id copied into every usage record. |
| `SessionId: string` | `string` | `__property UnicodeString SessionId;` | Session id copied into every usage record. |
| `UsageMeter: TsgcAIChatUsageMeter_Base` | [TsgcAIChatUsageMeter_Base](../types/TsgcAIChatUsageMeter_Base.md) | `__property TsgcAIChatUsageMeter_Base * UsageMeter;` | Measures the token usage and the cost of every request and can refuse requests over a budget. |
| `Guardrails: TsgcAIChatGuardrails_Base` | [TsgcAIChatGuardrails_Base](../types/TsgcAIChatGuardrails_Base.md) | `__property TsgcAIChatGuardrails_Base * Guardrails;` | Redacts personal data, validates structured answers and sets the tool rules of the agent. |
| `ModelAliases: TStringList` | `TStringList` | `__property TStringList * ModelAliases;` | Alias names for models, such as smart or fast, mapped to a model and optionally a provider. |
| `ProviderApiKeys: TStringList` | `TStringList` | `__property TStringList * ProviderApiKeys;` | API keys of other providers, used when an alias or a fallback moves a request to them. |
| `Fallbacks: TsgcAIChatFallbacks` | [TsgcAIChatFallbacks](../types/TsgcAIChatFallbacks.md) | `__property TsgcAIChatFallbacks * Fallbacks;` | Providers and models tried in order when a request fails with a connection error, HTTP 5xx, HTTP 429 or an unknown model. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `LastUsage: TsgcAIChatUsage (read-only)` | [TsgcAIChatUsage](../types/TsgcAIChatUsage.md) | `__property TsgcAIChatUsage * LastUsage /* read-only */;` | Provider, model and tokens of the last successful request. |
| `LastFinishReason: string (read-only)` | `string` | `__property UnicodeString LastFinishReason /* read-only */;` | Reason the provider gave for the end of the last answer. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChatMessage: TsgcAIChatMessageEvent` | [TsgcAIChatMessageEvent](../types/TsgcAIChatMessageEvent.md) | `__property TsgcAIChatMessageEvent OnChatMessage;` | Fired when a complete assistant response has been received. |
| `OnChatStream: TsgcAIChatStreamEvent` | [TsgcAIChatStreamEvent](../types/TsgcAIChatStreamEvent.md) | `__property TsgcAIChatStreamEvent OnChatStream;` | Fired for every partial chunk delivered while streaming. |
| `OnChatError: TsgcAIChatErrorEvent` | [TsgcAIChatErrorEvent](../types/TsgcAIChatErrorEvent.md) | `__property TsgcAIChatErrorEvent OnChatError;` | Fired when a chat request fails with an exception. |
| `OnChatUsage: TsgcAIChatUsageEvent` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) | `__property TsgcAIChatUsageEvent OnChatUsage;` | Fired with the provider, model and tokens of every request that reports usage. |
| `OnFallback: TsgcAIChatFallbackEvent` | [TsgcAIChatFallbackEvent](../types/TsgcAIChatFallbackEvent.md) | `__property TsgcAIChatFallbackEvent OnFallback;` | Fired when a failed request is sent to the next fallback. |
| `OnChatImage: TsgcAIChatImageEvent` | [TsgcAIChatImageEvent](../types/TsgcAIChatImageEvent.md) | `__property TsgcAIChatImageEvent OnChatImage;` |  |

## Methods

Delphi

```pascal
function Chat(const aMessage: string): string;
function ChatJSON(const aMessage: string): string;
function ChatAsync(const aMessage: string): IsgcFuture<string>;
function ChatStream(const aMessage: string): string;
function ChatWithSystem(const aSystem, aMessage: string): string;
function ChatWithImage(const aMessage, aImageFileName: string): string;
function ChatWithImageBase64(const aMessage, aImageBase64, aImageMediaType : string): string;
function ChatWithDocument(const aMessage, aFileName: string): string;
function ChatWithDocumentBase64(const aMessage, aBase64, aMediaType: string): string;
function ChatWithAttachments(const aMessage: string; const aAttachments: TsgcAIChatAttachments): string;
function ChatJSONWithAttachments(const aMessage: string; const aAttachments: TsgcAIChatAttachments): string;
function ChatWithTools(const aMessage: string; const aTools: TsgcAIChatToolDefinitions; const aToolCalls: TsgcAIChatToolCalls): string;
procedure AddToolResult(const aToolCallId, aToolName, aResult: string);
procedure ClearHistory;
function GetHistory: TsgcAIChatHistory;
procedure LoadModelAliasesFromFile(const aFileName: string);
procedure LoadModelAliasesFromJSON(const aJSON: string);
procedure LoadModelAliasesFromURL(const aURL: string);
function ResolveModel(const aModel: string; out aProvider: TsgcAIChatProvider): string;
```

C++Builder

```cpp
UnicodeString __fastcall Chat(const UnicodeString aMessage);
UnicodeString __fastcall ChatJSON(const UnicodeString aMessage);
IsgcFuture<string> __fastcall ChatAsync(const UnicodeString aMessage);
UnicodeString __fastcall ChatStream(const UnicodeString aMessage);
UnicodeString __fastcall ChatWithSystem(const UnicodeString aSystem, const UnicodeString aMessage);
UnicodeString __fastcall ChatWithImage(const UnicodeString aMessage, const UnicodeString aImageFileName);
UnicodeString __fastcall ChatWithImageBase64(const UnicodeString aMessage, const UnicodeString aImageBase64, const UnicodeString aImageMediaType);
UnicodeString __fastcall ChatWithDocument(const UnicodeString aMessage, const UnicodeString aFileName);
UnicodeString __fastcall ChatWithDocumentBase64(const UnicodeString aMessage, const UnicodeString aBase64, const UnicodeString aMediaType);
UnicodeString __fastcall ChatWithAttachments(const UnicodeString aMessage, TsgcAIChatAttachments * const aAttachments);
UnicodeString __fastcall ChatJSONWithAttachments(const UnicodeString aMessage, TsgcAIChatAttachments * const aAttachments);
UnicodeString __fastcall ChatWithTools(const UnicodeString aMessage, TsgcAIChatToolDefinitions * const aTools, TsgcAIChatToolCalls * const aToolCalls);
void __fastcall AddToolResult(const UnicodeString aToolCallId, const UnicodeString aToolName, const UnicodeString aResult);
void __fastcall ClearHistory();
TsgcAIChatHistory * __fastcall GetHistory();
void __fastcall LoadModelAliasesFromFile(const UnicodeString aFileName);
void __fastcall LoadModelAliasesFromJSON(const UnicodeString aJSON);
void __fastcall LoadModelAliasesFromURL(const UnicodeString aURL);
UnicodeString __fastcall ResolveModel(const UnicodeString aModel, TsgcAIChatProvider &aProvider);
```

| Methods | Description |
| --- | --- |
| `Chat` | Sends a user message and returns the full assistant response. |
| `ChatJSON` | Sends a user message and returns the answer as a JSON document, retrying once when it does not parse. |
| `ChatAsync` | Sends a user message on a background thread and returns a future that resolves to the assistant response. |
| `ChatStream` | Sends a user message and receives the response incrementally. |
| `ChatWithSystem` | One-shot chat with a custom system prompt that is not persisted. |
| `ChatWithDocument` | Sends a user message together with a PDF or image file and returns the assistant response. |
| `ChatWithDocumentBase64` | Sends a user message together with a document encoded as base64. |
| `ChatWithAttachments` | Sends a user message together with several documents and returns the assistant response. |
| `ChatJSONWithAttachments` | Sends a user message with documents and returns the answer as a JSON document. |
| `ChatWithTools` | Sends the history with a list of tools and returns the answer or the tool calls of the model. |
| `AddToolResult` | Adds the result of a tool call to the history. |
| `ClearHistory` | Removes every message stored in the conversation history. |
| `LoadModelAliasesFromFile` | Loads the model aliases from a text or JSON file. |
| `LoadModelAliasesFromJSON` | Loads the model aliases from a JSON document. |
| `LoadModelAliasesFromURL` | Downloads the model aliases from a URL. |
| `ResolveModel` | Returns the model id and the provider of an alias. |


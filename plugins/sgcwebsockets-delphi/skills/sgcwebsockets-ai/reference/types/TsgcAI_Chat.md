# TsgcAI_Chat

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Provider: TsgcAIChatProvider` | [TsgcAIChatProvider](./TsgcAIChatProvider.md) |
| `ChatOptions: TsgcAIChatOptions` | [TsgcAIChatOptions](./TsgcAIChatOptions.md) |
| `MaxHistoryMessages: Integer` | `Integer` |
| `SystemMessage: string` | `string` |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](./TsgcHTTPTLS_Options.md) |
| `LastUsage: TsgcAIChatUsage (read-only)` | [TsgcAIChatUsage](./TsgcAIChatUsage.md) |
| `LastFinishReason: string (read-only)` | `string` |
| `UserId: string` | `string` |
| `SessionId: string` | `string` |
| `UsageMeter: TsgcAIChatUsageMeter_Base` | [TsgcAIChatUsageMeter_Base](./TsgcAIChatUsageMeter_Base.md) |
| `Guardrails: TsgcAIChatGuardrails_Base` | [TsgcAIChatGuardrails_Base](./TsgcAIChatGuardrails_Base.md) |
| `ModelAliases: TStringList` | `TStringList` |
| `ProviderApiKeys: TStringList` | `TStringList` |
| `Fallbacks: TsgcAIChatFallbacks` | [TsgcAIChatFallbacks](./TsgcAIChatFallbacks.md) |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChatMessage: TsgcAIChatMessageEvent` | [TsgcAIChatMessageEvent](./TsgcAIChatMessageEvent.md) |
| `OnChatStream: TsgcAIChatStreamEvent` | [TsgcAIChatStreamEvent](./TsgcAIChatStreamEvent.md) |
| `OnChatError: TsgcAIChatErrorEvent` | [TsgcAIChatErrorEvent](./TsgcAIChatErrorEvent.md) |
| `OnChatImage: TsgcAIChatImageEvent` | [TsgcAIChatImageEvent](./TsgcAIChatImageEvent.md) |
| `OnChatUsage: TsgcAIChatUsageEvent` | [TsgcAIChatUsageEvent](./TsgcAIChatUsageEvent.md) |
| `OnFallback: TsgcAIChatFallbackEvent` | [TsgcAIChatFallbackEvent](./TsgcAIChatFallbackEvent.md) |

## Methods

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


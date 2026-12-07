# TsgcAI_Chat

kind: class
unit: sgcAI_Chat

## Properties

| Delphi | Type |
| --- | --- |
| `Provider: TsgcAIChatProvider` | `TsgcAIChatProvider` |
| `ChatOptions: TsgcAIChatOptions` | `TsgcAIChatOptions` |
| `MaxHistoryMessages: Integer` | `Integer` |
| `SystemMessage: string` | `string` |
| `TLSOptions: TsgcHTTPTLS_Options` | `TsgcHTTPTLS_Options` |
| `LastUsage: TsgcAIChatUsage (read-only)` | `TsgcAIChatUsage` |
| `LastFinishReason: string (read-only)` | `string` |
| `UserId: string` | `string` |
| `SessionId: string` | `string` |
| `UsageMeter: TsgcAIChatUsageMeter_Base` | `TsgcAIChatUsageMeter_Base` |
| `Guardrails: TsgcAIChatGuardrails_Base` | `TsgcAIChatGuardrails_Base` |
| `ModelAliases: TStringList` | `TStringList` |
| `ProviderApiKeys: TStringList` | `TStringList` |
| `Fallbacks: TsgcAIChatFallbacks` | `TsgcAIChatFallbacks` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChatMessage: TsgcAIChatMessageEvent` | `TsgcAIChatMessageEvent` |
| `OnChatStream: TsgcAIChatStreamEvent` | `TsgcAIChatStreamEvent` |
| `OnChatError: TsgcAIChatErrorEvent` | `TsgcAIChatErrorEvent` |
| `OnChatImage: TsgcAIChatImageEvent` | `TsgcAIChatImageEvent` |
| `OnChatUsage: TsgcAIChatUsageEvent` | `TsgcAIChatUsageEvent` |
| `OnFallback: TsgcAIChatFallbackEvent` | `TsgcAIChatFallbackEvent` |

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


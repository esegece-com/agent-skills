# TsgcAIChat

unit: sgcAI
Edition: Standard

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Provider: TsgcAIChatProvider` | [TsgcAIChatProvider](../types/TsgcAIChatProvider.md) | `__property TsgcAIChatProvider * Provider;` | Selects the AI backend used by the component. |
| `ChatOptions: TsgcAIChatOptions` | [TsgcAIChatOptions](../types/TsgcAIChatOptions.md) | `__property TsgcAIChatOptions * ChatOptions;` | Connection and sampling options shared by every provider. |
| `MaxHistoryMessages: Integer` | `Integer` | `__property int MaxHistoryMessages;` | Maximum number of messages kept in the conversation history. |
| `SystemMessage: string` | `string` | `__property UnicodeString SystemMessage;` | Persistent system prompt applied to every chat request. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnChatMessage: TsgcAIChatMessageEvent` | [TsgcAIChatMessageEvent](../types/TsgcAIChatMessageEvent.md) | `__property TsgcAIChatMessageEvent OnChatMessage;` | Fired when a complete assistant response has been received. |
| `OnChatStream: TsgcAIChatStreamEvent` | [TsgcAIChatStreamEvent](../types/TsgcAIChatStreamEvent.md) | `__property TsgcAIChatStreamEvent OnChatStream;` | Fired for every partial chunk delivered while streaming. |
| `OnChatError: TsgcAIChatErrorEvent` | [TsgcAIChatErrorEvent](../types/TsgcAIChatErrorEvent.md) | `__property TsgcAIChatErrorEvent OnChatError;` | Fired when a chat request fails with an exception. |

## Methods

Delphi

```pascal
function Chat(const aMessage: string): string;
function ChatAsync(const aMessage: string): IsgcFuture<string>;
function ChatStream(const aMessage: string): string;
function ChatWithSystem(const aSystem, aMessage: string): string;
procedure ClearHistory;
function GetHistory: TsgcAIChatHistory;
```

C++Builder

```cpp
UnicodeString __fastcall Chat(const UnicodeString aMessage);
IsgcFuture<string> __fastcall ChatAsync(const UnicodeString aMessage);
UnicodeString __fastcall ChatStream(const UnicodeString aMessage);
UnicodeString __fastcall ChatWithSystem(const UnicodeString aSystem, const UnicodeString aMessage);
void __fastcall ClearHistory();
TsgcAIChatHistory * __fastcall GetHistory();
```

| Methods | Description |
| --- | --- |
| `Chat` | Sends a user message and returns the full assistant response. |
| `ChatAsync` | Sends a user message on a background thread and returns a future that resolves to the assistant response. |
| `ChatStream` | Sends a user message and receives the response incrementally. |
| `ChatWithSystem` | One-shot chat with a custom system prompt that is not persisted. |
| `ClearHistory` | Removes every message stored in the conversation history. |


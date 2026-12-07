# TsgcAIChat

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcAIChat is a single component that works with any AI provider.

TsgcAIChat is a single component that works with any AI provider. Switch providers by changing one property. The component includes built-in conversation history management, making it easy to build chat applications without manually tracking messages.

### Supported Providers

- OpenAI
- Anthropic
- Gemini
- DeepSeek
- Ollama
- Grok
- Mistral

### Structured Output

Set **ChatOptions.ResponseFormat** to `rfJSON` or to `rfJSONSchema` and call **ChatJSON** to get the answer as a JSON document, whichever provider is selected. TsgcAIChat Structured Output describes the options and what each provider receives.

### Documents and PDF

Send PDF documents and images with a message using **ChatWithDocument**, **ChatWithDocumentBase64**, **ChatWithAttachments** and **ChatJSONWithAttachments**. PDF input is accepted by OpenAI, Anthropic and Gemini; DeepSeek, Grok, Mistral and Ollama accept images only. TsgcAIChat Documents and PDF describes the methods and the attachments list, and TsgcAIDocumentExtractor turns documents into validated structured data.

### Tool Calling

Call **ChatWithTools** with a list of tools and the model can ask your application to run them; add every result with **AddToolResult** and call it again. TsgcAIChat Tool Calling describes the methods and what each provider receives, and TsgcAIAgent runs the whole loop for you, with local and MCP tools.

### Model Aliases and Fallback

**ChatOptions.Model** can hold a name such as smart or fast, mapped to a model and a provider in **ModelAliases** and loaded from code, a file, JSON or a URL. **Fallbacks** lists providers and models tried in order when a request fails with a connection error, HTTP 5xx, HTTP 429 or an unknown model. Read more in TsgcAIChat Model Aliases and TsgcAIChat Fallback.

### Token Usage

After every request, LastUsage holds the provider, the model and the input, output and cached tokens, and OnChatUsage reports them with the **UserId** and **SessionId** you set. Assign a TsgcAIUsageMeter to **UsageMeter** to total costs and enforce budgets. LastFinishReason tells why the provider ended the last answer, for example because it reached the token limit.

### Guardrails

Assign a TsgcAIGuardrails to **Guardrails** to redact personal data before it reaches the provider, validate structured answers against a JSON schema and set the tool rules of the agent.

### Platforms

TsgcAIChat compiles for every platform Delphi targets: Windows (Win32 and Win64), macOS (Intel and ARM), Linux64, iOS and Android, and the IDE offers it on forms for all of them. HTTPS requests to the provider need the same TLS setup as every other sgcWebSockets HTTP client, for example the OpenSSL libraries on Linux. Read more in OpenSSL and TLSOptions.

The audio components that call Windows APIs stay Windows only: TsgcAudioRecorderMCI, TsgcAudioRecorderWave, TsgcAudioPlayerMCI and TsgcTextToSpeechSystem.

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
function ChatWithImageBase64(const aMessage, aImageBase64, aImageMediaType: string): string;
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

## Method details

### Chat

Sends a user message and returns the full assistant response.

```pascal
function Chat(const aMessage: string): string;
```

```cpp
UnicodeString __fastcall Chat(const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** Complete assistant reply, or an empty string when the request fails (the error is reported through `OnChatError`). (`string`)

**Remarks**

Appends `aMessage` to the internal history as a user turn, dispatches a non-streaming request to the underlying provider using the current `ChatOptions` and `SystemMessage`, parses the response, stores the assistant reply in history, raises `OnChatMessage` with role `assistant`, and returns the assistant text. Exceptions raised during the request are caught and forwarded to `OnChatError`; in that case the function returns an empty string. Use `ChatStream` when you need incremental chunks instead of a single blocking call.

**Example**

```pascal
oChat.Provider := aicpOpenAI;
oChat.ChatOptions.ApiKey := 'API_KEY';
oChat.ChatOptions.Model := 'gpt-6-luna';
WriteLn(oChat.Chat('Hello!'));
```

### ChatJSON

Sends a user message and returns the answer as a JSON document, retrying once when it does not parse.

```pascal
function ChatJSON(const aMessage: string): string;
```

```cpp
UnicodeString __fastcall ChatJSON(const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** The answer of the provider, as JSON text. (`string`)

**Remarks**

ChatJSON builds the request with the current ChatOptions, **ResponseFormat** included, so set that property to `rfJSON` or to `rfJSONSchema` before calling it. See TsgcAIChat Structured Output for what each provider receives.

The answer is parsed in strict mode. When it parses, it is returned as it came, stored in the history as the assistant turn and raised through **OnChatMessage**. When it does not parse, or when the provider returned an empty message content, the question is sent again **once**, with the parse error and the json instruction appended to it, and a second unparseable answer raises **EsgcAIChat**. Markdown fences are not stripped, so a fenced answer is simply an answer that does not parse.

Unlike Chat, ChatJSON does not swallow errors: a transport error, a provider error and the schema validation of ChatOptions.JSONSchema all propagate to the caller instead of reaching **OnChatError**.

**Example**

```pascal
oChat.ChatOptions.ResponseFormat := rfJSON;
try
  vJSON := oChat.ChatJSON('List three Delphi IDE shortcuts as JSON');
except
  on E: EsgcAIChat do
    ShowMessage(E.Message);
end;
```

```cpp
oChat->ChatOptions->ResponseFormat = rfJSON;
try
{
  String vJSON = oChat->ChatJSON("List three Delphi IDE shortcuts as JSON");
}
catch (Exception &E)
{
  ShowMessage(E.Message);
}
```

### ChatAsync

Sends a user message on a background thread and returns a future that resolves to the assistant response.

```pascal
function ChatAsync(const aMessage: string): IsgcFuture<string>;
```

```cpp
IsgcFuture<string> __fastcall ChatAsync(const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** An `IsgcFuture<string>` that resolves to the complete assistant reply. Call `Await` to block until the reply arrives, `ThenProc` to consume it in a continuation, `OnError` to handle failures, and `Cancel` to abort the request.

**Remarks**

ChatAsync is the future-style counterpart of Chat: the request runs on a background thread and the method returns immediately, so UI threads are never blocked while the provider generates the response. The conversation history, `ChatOptions`, `SystemMessage` and the `OnChatMessage`/`OnChatError` events behave exactly as with `Chat`. Calling `Cancel` aborts the underlying HTTP request to the provider, so a slow completion can be interrupted instead of waiting for it to finish. Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

**Example**

```pascal
oChat.Provider := aicpOpenAI;
oChat.ChatOptions.ApiKey := 'API_KEY';
oChat.ChatOptions.Model := 'gpt-6-luna';
oChat.ChatAsync('Hello!')
  .ThenProc(procedure(const aReply: string)
    begin
      WriteLn(aReply);
    end)
  .OnError(procedure(E: Exception)
    begin
      WriteLn('Chat failed: ' + E.Message);
    end);
```

### ChatStream

Sends a user message and receives the response incrementally.

```pascal
function ChatStream(const aMessage: string): string;
```

```cpp
UnicodeString __fastcall ChatStream(const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message appended to the history and streamed to the provider. |

**Returns:** Accumulated assistant reply after the stream ends, equivalent to concatenating every `aChunk` delivered through `OnChatStream`. Empty when the call fails. (`string`)

**Remarks**

Same semantics as `Chat` but sets the provider stream flag so partial tokens are delivered through `OnChatStream` as they arrive. Set the `Cancel` parameter of that event to True to stop reading further chunks. Once the stream terminates the accumulated text is stored in history and emitted as a single `OnChatMessage` with role `assistant`. If the provider ignores streaming and returns a full response the component falls back to parsing it as a non-streaming payload. Errors are forwarded to `OnChatError`.

**Example**

```pascal
oChat.OnChatStream := OnStream;
oChat.ChatStream('Tell me a story.');

procedure TForm1.OnStream(Sender: TObject; const aChunk: string;
  var Cancel: Boolean);
begin
  Memo1.Text := Memo1.Text + aChunk;
end;
```

### ChatWithSystem

One-shot chat with a custom system prompt that is not persisted.

```pascal
function ChatWithSystem(const aSystem, aMessage: string): string;
```

```cpp
UnicodeString __fastcall ChatWithSystem(const UnicodeString aSystem, const UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSystem` | `const string` | System prompt used only for this call; the previous `SystemMessage` is restored afterwards. |
| `aMessage` | `const string` | User message delivered to the selected provider. |

**Returns:** Assistant reply for this request. Empty on failure. (`string`)

**Remarks**

Temporarily overrides `SystemMessage` with `aSystem`, invokes `Chat(aMessage)` and restores the previous value in a try/finally, even if the request fails. Handy for changing persona or task instructions for a single turn without touching component state. Conversation history is still updated like a regular `Chat` call.

**Example**

```pascal
WriteLn(oChat.ChatWithSystem('Reply in French.', 'Good morning!'));
```

### ChatWithDocument

Sends a user message together with a PDF or image file and returns the assistant response.

```pascal
function ChatWithDocument(const aMessage, aFileName: string): string;
```

```cpp
UnicodeString __fastcall ChatWithDocument(const UnicodeString aMessage, const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message, for example the question about the document. |
| `aFileName` | `const string` | Full path of the PDF or image file. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

The file is read, encoded as base64 and attached to the user message. The media type comes from the extension: .pdf, .png, .jpg, .jpeg, .gif or .webp. The message and the document are stored in the history, so follow up questions can refer to the document without sending it again.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string. An unsupported extension is reported the same way.

**Example**

```pascal
vAnswer := oChat.ChatWithDocument('Summarise this report', 'report.pdf');
```

```cpp
String vAnswer = oChat->ChatWithDocument("Summarise this report", "report.pdf");
```

### ChatWithDocumentBase64

Sends a user message together with a document encoded as base64.

```pascal
function ChatWithDocumentBase64(const aMessage, aBase64, aMediaType: string): string;
```

```cpp
UnicodeString __fastcall ChatWithDocumentBase64(const UnicodeString aMessage, const UnicodeString aBase64, const UnicodeString aMediaType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message. |
| `aBase64` | `const string` | Content of the document, base64 encoded. |
| `aMediaType` | `const string` | Media type of the document. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

Use it when the document is already in memory. `aMediaType` is the media type of the data, for example `application/pdf`, `image/png` or `image/jpeg`.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string.

**Example**

```pascal
vAnswer := oChat.ChatWithDocumentBase64('What is the total?', vBase64, 'application/pdf');
```

```cpp
String vAnswer = oChat->ChatWithDocumentBase64("What is the total?", vBase64, "application/pdf");
```

### ChatWithAttachments

Sends a user message together with several documents and returns the assistant response.

```pascal
function ChatWithAttachments(const aMessage: string; const aAttachments: TsgcAIChatAttachments): string;
```

```cpp
UnicodeString __fastcall ChatWithAttachments(const UnicodeString aMessage, TsgcAIChatAttachments * const aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message. |
| `aAttachments` | `const TsgcAIChatAttachments` | The documents to send. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

Every attachment is sent, in order, with the message. The attachments are copied into the history and `aAttachments` stays owned by the caller, so free it after the call.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string.

**Example**

```pascal
oAttachments := TsgcAIChatAttachments.Create;
Try
  oAttachments.AddFile('invoice.pdf');
  oAttachments.AddFile('delivery_note.png');
  vAnswer := oChat.ChatWithAttachments('Do both documents match?', oAttachments);
Finally
  oAttachments.Free;
End;
```

### ChatJSONWithAttachments

Sends a user message with documents and returns the answer as a JSON document.

```pascal
function ChatJSONWithAttachments(const aMessage: string; const aAttachments: TsgcAIChatAttachments): string;
```

```cpp
UnicodeString __fastcall ChatJSONWithAttachments(const UnicodeString aMessage, TsgcAIChatAttachments * const aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message. |
| `aAttachments` | `const TsgcAIChatAttachments` | The documents to send. |

**Returns:** The answer of the provider, as JSON text. (`string`)

**Remarks**

The same pipeline as ChatJSON, with the documents on the user message: set **ChatOptions.ResponseFormat** to `rfJSON` or `rfJSONSchema` first, the answer is parsed and retried once when it is not valid JSON, and errors propagate to the caller instead of reaching OnChatError.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

TsgcAIDocumentExtractor uses this method and adds schema validation, presets and per field confidence on top of it.

**Example**

```pascal
oChat.ChatOptions.ResponseFormat := rfJSON;
oAttachments := TsgcAIChatAttachments.Create;
Try
  oAttachments.AddFile('receipt.jpg');
  vJSON := oChat.ChatJSONWithAttachments('Return the total and the date as json', oAttachments);
Finally
  oAttachments.Free;
End;
```

### ChatWithTools

Sends the history with a list of tools and returns the answer or the tool calls of the model.

```pascal
function ChatWithTools(const aMessage: string; const aTools: TsgcAIChatToolDefinitions; const aToolCalls: TsgcAIChatToolCalls): string;
```

```cpp
UnicodeString __fastcall ChatWithTools(const UnicodeString aMessage, TsgcAIChatToolDefinitions * const aTools, TsgcAIChatToolCalls * const aToolCalls);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | User message added to the history first. Empty to continue after the tool results. |
| `aTools` | `TsgcAIChatToolDefinitions` | The tools offered to the model. The caller owns the list. |
| `aToolCalls` | `TsgcAIChatToolCalls` | Filled with the calls of the model, empty when the model answered. The caller owns the list. |

**Returns:** The answer of the model, or the text sent with the tool calls. (`string`)

**Remarks**

When aMessage is not empty it is added to the history as a user turn first; call it with an empty message to continue after AddToolResult. The history is sent with the tools of aTools.

When the model asks for tools, aToolCalls is filled (Id, Name and Arguments of every call), the assistant turn with the calls is stored in the history, and the result is the text the model sent with the calls, often empty. Otherwise aToolCalls.Count is 0 and the result is the answer, stored in the history like Chat does. Add a result for every call before the next request.

Unlike Chat, an error fires OnChatError and is then raised. The request of every provider is built in its own format; see TsgcAIChat Tool Calling. TsgcAIAgent runs this loop for you.

**Example**

```pascal
vAnswer := oChat.ChatWithTools('What is the weather in Paris?', oTools, oCalls);
while oCalls.Count > 0 do
begin
  for i := 0 to oCalls.Count - 1 do
    oChat.AddToolResult(oCalls[i].Id, oCalls[i].Name,
      GetWeather(oCalls[i].Arguments));
  vAnswer := oChat.ChatWithTools('', oTools, oCalls);
end;
```

```cpp
String vAnswer = oChat->ChatWithTools("What is the weather in Paris?", oTools, oCalls);
while (oCalls->Count > 0)
{
  for (int i = 0; i < oCalls->Count; i++)
    oChat->AddToolResult(oCalls->Items[i]->Id, oCalls->Items[i]->Name,
      GetWeather(oCalls->Items[i]->Arguments));
  vAnswer = oChat->ChatWithTools("", oTools, oCalls);
}
```

### AddToolResult

Adds the result of a tool call to the history.

```pascal
procedure AddToolResult(const aToolCallId, aToolName, aResult: string);
```

```cpp
void __fastcall AddToolResult(const UnicodeString aToolCallId, const UnicodeString aToolName, const UnicodeString aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolCallId` | `const string` | Id of the call, from TsgcAIChatToolCall.Id. |
| `aToolName` | `const string` | Name of the tool, from TsgcAIChatToolCall.Name. |
| `aResult` | `const string` | Result of the tool as text. JSON text is best. |

**Remarks**

Appends a turn with the role `aicrTool`, the result as content, and the id and name of the call. Nothing is sent: the next ChatWithTools sends the results in the format of the provider. Add one result for every call returned by ChatWithTools, with the Id and Name of that call.

A result whose call was removed from the history by MaxHistoryMessages is not sent, so the provider never receives a result without its call.

**Example**

```pascal
oChat.AddToolResult(oCalls[0].Id, oCalls[0].Name, '{"celsius":18}');
```

```cpp
oChat->AddToolResult(oCalls->Items[0]->Id, oCalls->Items[0]->Name, "{\"celsius\":18}");
```

### ClearHistory

Removes every message stored in the conversation history.

```pascal
procedure ClearHistory;
```

```cpp
void __fastcall ClearHistory();
```

**Remarks**

Discards all user and assistant messages kept in the internal history so the next `Chat` or `ChatStream` request starts a fresh conversation. `SystemMessage`, `ChatOptions` and `Provider` are left untouched. Call it between independent sessions or whenever the context window should be reset.

**Example**

```pascal
oChat.ClearHistory;
```

### LoadModelAliasesFromFile

Loads the model aliases from a text or JSON file.

```pascal
procedure LoadModelAliasesFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadModelAliasesFromFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Text or JSON file with the aliases. |

**Remarks**

The file holds either the `alias=value` lines of ModelAliases or the JSON document of LoadModelAliasesFromJSON: it is read as JSON when the first character that is not blank is `{`. A UTF-8 BOM is skipped. In the text format, blank lines and lines that start with # are skipped, and names and values are trimmed.

The loaded aliases replace the current ones. See TsgcAIChat Model Aliases.

**Example**

```pascal
oChat.LoadModelAliasesFromFile('models.txt');
```

```cpp
oChat->LoadModelAliasesFromFile("models.txt");
```

### LoadModelAliasesFromJSON

Loads the model aliases from a JSON document.

```pascal
procedure LoadModelAliasesFromJSON(const aJSON: string);
```

```cpp
void __fastcall LoadModelAliasesFromJSON(const UnicodeString aJSON);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJSON` | `const string` | JSON document with an aliases object. |

**Remarks**

The document has an `aliases` object whose members are the aliases: `{"aliases":{"smart":"anthropic:claude-opus-5-5","fast":"gpt-6-luna"}}`. The values use the same syntax as ModelAliases.

The loaded aliases replace the current ones. A document without an aliases object leaves the list empty. A document that is not valid JSON raises **EsgcAIChat** with the text `The model aliases are not a valid JSON document:` and the parser error, and the current aliases are kept.

**Example**

```pascal
oChat.LoadModelAliasesFromJSON('{"aliases":{"smart":"anthropic:claude-opus-5-5",' +
  '"fast":"gpt-6-luna"}}');
```

```cpp
oChat->LoadModelAliasesFromJSON("{\"aliases\":{\"smart\":\"anthropic:claude-opus-5-5\","
  "\"fast\":\"gpt-6-luna\"}}");
```

### LoadModelAliasesFromURL

Downloads the model aliases from a URL.

```pascal
procedure LoadModelAliasesFromURL(const aURL: string);
```

```cpp
void __fastcall LoadModelAliasesFromURL(const UnicodeString aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `const string` | URL of the text or JSON document. |

**Remarks**

Downloads the aliases with the sgc HTTP client and the TLSOptions of the component, following redirects. The answer may use the text format or the JSON format, exactly like LoadModelAliasesFromFile, and the loaded aliases replace the current ones.

The download is synchronous and an HTTP or connection error is raised. Use it to change the models of every installed application from one place.

**Example**

```pascal
oChat.LoadModelAliasesFromURL('https://config.example.com/ai/models.json');
```

```cpp
oChat->LoadModelAliasesFromURL("https://config.example.com/ai/models.json");
```

### ResolveModel

Returns the model id and the provider of an alias.

```pascal
function ResolveModel(const aModel: string; out aProvider: TsgcAIChatProvider): string;
```

```cpp
UnicodeString __fastcall ResolveModel(const UnicodeString aModel, TsgcAIChatProvider &aProvider);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aModel` | `const string` | A model id or an alias. |
| `aProvider` | `out TsgcAIChatProvider` | The provider the request would use. |

**Returns:** The model id the request would send. (`string`)

**Remarks**

Applies ModelAliases to aModel, the same way a request does. A name that is not an alias is returned unchanged and aProvider is the Provider of the component. Nothing is sent.

**Example**

```pascal
vModel := oChat.ResolveModel('smart', vProvider);
if vProvider = aicpAnthropic then
  Memo1.Lines.Add('smart is ' + vModel + ' on Anthropic');
```

```cpp
TsgcAIChatProvider vProvider;
String vModel = oChat->ResolveModel("smart", vProvider);
if (vProvider == aicpAnthropic)
  Memo1->Lines->Add("smart is " + vModel + " on Anthropic");
```


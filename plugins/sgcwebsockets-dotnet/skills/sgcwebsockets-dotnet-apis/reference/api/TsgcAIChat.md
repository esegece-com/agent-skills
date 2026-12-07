# TsgcAIChat

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAIChatOptions ChatOptions { get; set; }` | [TsgcAIChatOptions](../types/TsgcAIChatOptions.md) | Connection and sampling options shared by every provider. |
| `TsgcAIChatFallbacks Fallbacks { get; set; }` | [TsgcAIChatFallbacks](../types/TsgcAIChatFallbacks.md) | Providers and models tried in order when a request fails with a connection error, HTTP 5xx, HTTP 429 or an unknown model. |
| `TsgcAIChatGuardrails_Base Guardrails { get; set; }` | [TsgcAIChatGuardrails_Base](../types/TsgcAIChatGuardrails_Base.md) | Redacts personal data, validates structured answers and sets the tool rules of the agent. |
| `string LastFinishReason { get; }` | `string` | Reason the provider gave for the end of the last answer. |
| `TsgcAIChatUsage LastUsage { get; }` | [TsgcAIChatUsage](../types/TsgcAIChatUsage.md) | Provider, model and tokens of the last successful request. |
| `int MaxHistoryMessages { get; set; }` | `int` | Maximum number of messages kept in the conversation history. |
| `List<string> ModelAliases { get; set; }` | `List<string>` | Alias names for models, such as smart or fast, mapped to a model and optionally a provider. |
| `TsgcAIChatProvider Provider { get; set; }` | [TsgcAIChatProvider](../types/TsgcAIChatProvider.md) | Selects the AI backend used by the component. |
| `List<string> ProviderApiKeys { get; set; }` | `List<string>` | API keys of other providers, used when an alias or a fallback moves a request to them. |
| `string SessionId { get; set; }` | `string` | Session id copied into every usage record. |
| `string SystemMessage { get; set; }` | `string` | Persistent system prompt applied to every chat request. |
| `TsgcAIChatUsageMeter_Base UsageMeter { get; set; }` | [TsgcAIChatUsageMeter_Base](../types/TsgcAIChatUsageMeter_Base.md) | Measures the token usage and the cost of every request and can refuse requests over a budget. |
| `string UserId { get; set; }` | `string` | User id copied into every usage record. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnChatError` | [TsgcAIChatErrorEvent](../types/TsgcAIChatErrorEvent.md) | Fired when a chat request fails with an exception. |
| `OnChatMessage` | [TsgcAIChatMessageEvent](../types/TsgcAIChatMessageEvent.md) | Fired when a complete assistant response has been received. |
| `OnChatStream` | [TsgcAIChatStreamEvent](../types/TsgcAIChatStreamEvent.md) | Fired for every partial chunk delivered while streaming. |
| `OnChatUsage` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) | Fired with the provider, model and tokens of every request that reports usage. |
| `OnFallback` | [TsgcAIChatFallbackEvent](../types/TsgcAIChatFallbackEvent.md) | Fired when a failed request is sent to the next fallback. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddToolResult(string aToolCallId, string aToolName, string aResult)` | `void` | Adds the result of a tool call to the history. |
| `string Chat(string aMessage)` | `string` | Sends a user message and returns the full assistant response. |
| `Task<string> ChatAsync(string aMessage, CancellationToken aCancellationToken)` | `Task<string>` | Sends a user message on a background thread and returns a future that resolves to the assistant response. |
| `string ChatJSON(string aMessage)` | `string` | Sends a user message and returns the answer as a JSON document, retrying once when it does not parse. |
| `string ChatJSONWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments)` | `string` | Sends a user message with documents and returns the answer as a JSON document. |
| `string ChatStream(string aMessage)` | `string` | Sends a user message and receives the response incrementally. |
| `string ChatWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments)` | `string` | Sends a user message together with several documents and returns the assistant response. |
| `string ChatWithDocument(string aMessage, string aFileName)` | `string` | Sends a user message together with a PDF or image file and returns the assistant response. |
| `string ChatWithDocumentBase64(string aMessage, string aBase64, string aMediaType)` | `string` | Sends a user message together with a document encoded as base64. |
| `string ChatWithImage(string aMessage, string aImageFileName)` | `string` | |
| `string ChatWithImageBase64(string aMessage, string aImageBase64, string aImageMediaType)` | `string` | |
| `string ChatWithSystem(string aSystem, string aMessage)` | `string` | One-shot chat with a custom system prompt that is not persisted. |
| `string ChatWithTools(string aMessage, TsgcAIChatToolDefinitions aTools, TsgcAIChatToolCalls aToolCalls)` | `string` | Sends the history with a list of tools and returns the answer or the tool calls of the model. |
| `void ClearHistory()` | `void` | Removes every message stored in the conversation history. |
| `void Dispose()` | `void` | |
| `TsgcAIChatHistory GetHistory()` | [TsgcAIChatHistory](../types/TsgcAIChatHistory.md) | |
| `void LoadModelAliasesFromFile(string aFileName)` | `void` | Loads the model aliases from a text or JSON file. |
| `void LoadModelAliasesFromJSON(string aJSON)` | `void` | Loads the model aliases from a JSON document. |
| `void LoadModelAliasesFromURL(string aURL)` | `void` | Downloads the model aliases from a URL. |
| `string ResolveModel(string aModel, out TsgcAIChatProvider aProvider)` | `string` | Returns the model id and the provider of an alias. |

## Method details

### AddToolResult

Adds the result of a tool call to the history.

```csharp
void AddToolResult(string aToolCallId, string aToolName, string aResult);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aToolCallId` | `string` | Id of the call, from TsgcAIChatToolCall.Id. |
| `aToolName` | `string` | Name of the tool, from TsgcAIChatToolCall.Name. |
| `aResult` | `string` | Result of the tool as text. JSON text is best. |

**Remarks**

Appends a turn with the role `aicrTool`, the result as content, and the id and name of the call. Nothing is sent: the next ChatWithTools sends the results in the format of the provider. Add one result for every call returned by ChatWithTools, with the Id and Name of that call.

A result whose call was removed from the history by MaxHistoryMessages is not sent, so the provider never receives a result without its call.

**Example**

```csharp
chat.AddToolResult(calls[0].Id, calls[0].Name, "{\"celsius\":18}");
```

### Chat

Sends a user message and returns the full assistant response.

```csharp
string Chat(string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** Complete assistant reply, or an empty string when the request fails (the error is reported through `OnChatError`). (`string`)

**Remarks**

Appends `aMessage` to the internal history as a user turn, dispatches a non-streaming request to the underlying provider using the current `ChatOptions` and `SystemMessage`, parses the response, stores the assistant reply in history, raises `OnChatMessage` with role `assistant`, and returns the assistant text. Exceptions raised during the request are caught and forwarded to `OnChatError`; in that case the function returns an empty string. Use `ChatStream` when you need incremental chunks instead of a single blocking call.

### ChatAsync

Sends a user message on a background thread and returns a future that resolves to the assistant response.

```csharp
Task<string> ChatAsync(string aMessage, CancellationToken aCancellationToken);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** An `IsgcFuture<string>` that resolves to the complete assistant reply. Call `Await` to block until the reply arrives, `ThenProc` to consume it in a continuation, `OnError` to handle failures, and `Cancel` to abort the request. (`Task<string>`)

**Remarks**

ChatAsync is the future-style counterpart of Chat: the request runs on a background thread and the method returns immediately, so UI threads are never blocked while the provider generates the response. The conversation history, `ChatOptions`, `SystemMessage` and the `OnChatMessage`/`OnChatError` events behave exactly as with `Chat`. Calling `Cancel` aborts the underlying HTTP request to the provider, so a slow completion can be interrupted instead of waiting for it to finish. Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

### ChatJSON

Sends a user message and returns the answer as a JSON document, retrying once when it does not parse.

```csharp
string ChatJSON(string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message to append to the conversation history and send to the selected provider. |

**Returns:** The answer of the provider, as JSON text. (`string`)

**Remarks**

ChatJSON builds the request with the current ChatOptions, **ResponseFormat** included, so set that property to `rfJSON` or to `rfJSONSchema` before calling it. See TsgcAIChat Structured Output for what each provider receives.

The answer is parsed in strict mode. When it parses, it is returned as it came, stored in the history as the assistant turn and raised through **OnChatMessage**. When it does not parse, or when the provider returned an empty message content, the question is sent again **once**, with the parse error and the json instruction appended to it, and a second unparseable answer raises **EsgcAIChat**. Markdown fences are not stripped, so a fenced answer is simply an answer that does not parse.

Unlike Chat, ChatJSON does not swallow errors: a transport error, a provider error and the schema validation of ChatOptions.JSONSchema all propagate to the caller instead of reaching **OnChatError**.

**Example**

```csharp
chat.ChatOptions.ResponseFormat = TsgcAIChatResponseFormat.rfJSON;
var json = chat.ChatJSON("List three Delphi IDE shortcuts as JSON");
```

### ChatJSONWithAttachments

Sends a user message with documents and returns the answer as a JSON document.

```csharp
string ChatJSONWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message. |
| `aAttachments` | `TsgcAIChatAttachments` | The documents to send. |

**Returns:** The answer of the provider, as JSON text. (`string`)

**Remarks**

The same pipeline as ChatJSON, with the documents on the user message: set **ChatOptions.ResponseFormat** to `rfJSON` or `rfJSONSchema` first, the answer is parsed and retried once when it is not valid JSON, and errors propagate to the caller instead of reaching OnChatError.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

TsgcAIDocumentExtractor uses this method and adds schema validation, presets and per field confidence on top of it.

**Example**

```csharp
chat.ChatOptions.ResponseFormat = TsgcAIChatResponseFormat.rfJSON;
var attachments = new TsgcAIChatAttachments();
attachments.AddFile("receipt.jpg");
string json = chat.ChatJSONWithAttachments("Return the total and the date as json", attachments);
```

### ChatStream

Sends a user message and receives the response incrementally.

```csharp
string ChatStream(string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message appended to the history and streamed to the provider. |

**Returns:** Accumulated assistant reply after the stream ends, equivalent to concatenating every `aChunk` delivered through `OnChatStream`. Empty when the call fails. (`string`)

**Remarks**

Same semantics as `Chat` but sets the provider stream flag so partial tokens are delivered through `OnChatStream` as they arrive. Set the `Cancel` parameter of that event to True to stop reading further chunks. Once the stream terminates the accumulated text is stored in history and emitted as a single `OnChatMessage` with role `assistant`. If the provider ignores streaming and returns a full response the component falls back to parsing it as a non-streaming payload. Errors are forwarded to `OnChatError`.

### ChatWithAttachments

Sends a user message together with several documents and returns the assistant response.

```csharp
string ChatWithAttachments(string aMessage, TsgcAIChatAttachments aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message. |
| `aAttachments` | `TsgcAIChatAttachments` | The documents to send. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

Every attachment is sent, in order, with the message. The attachments are copied into the history and `aAttachments` stays owned by the caller, so free it after the call.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string.

**Example**

```csharp
var attachments = new TsgcAIChatAttachments();
attachments.AddFile("invoice.pdf");
attachments.AddFile("delivery_note.png");
string answer = chat.ChatWithAttachments("Do both documents match?", attachments);
```

### ChatWithDocument

Sends a user message together with a PDF or image file and returns the assistant response.

```csharp
string ChatWithDocument(string aMessage, string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message, for example the question about the document. |
| `aFileName` | `string` | Full path of the PDF or image file. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

The file is read, encoded as base64 and attached to the user message. The media type comes from the extension: .pdf, .png, .jpg, .jpeg, .gif or .webp. The message and the document are stored in the history, so follow up questions can refer to the document without sending it again.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string. An unsupported extension is reported the same way.

**Example**

```csharp
string answer = chat.ChatWithDocument("Summarise this report", "report.pdf");
```

### ChatWithDocumentBase64

Sends a user message together with a document encoded as base64.

```csharp
string ChatWithDocumentBase64(string aMessage, string aBase64, string aMediaType);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message. |
| `aBase64` | `string` | Content of the document, base64 encoded. |
| `aMediaType` | `string` | Media type of the document. |

**Returns:** The assistant response, or an empty string on error. (`string`)

**Remarks**

Use it when the document is already in memory. `aMediaType` is the media type of the data, for example `application/pdf`, `image/png` or `image/jpeg`.

See TsgcAIChat Documents and PDF for the providers that accept PDF documents.

Like Chat, a transport error, a provider error or a document the provider does not accept is reported through **OnChatError** and the method returns an empty string.

**Example**

```csharp
string answer = chat.ChatWithDocumentBase64("What is the total?", base64, "application/pdf");
```

### ChatWithSystem

One-shot chat with a custom system prompt that is not persisted.

```csharp
string ChatWithSystem(string aSystem, string aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aSystem` | `string` | System prompt used only for this call; the previous `SystemMessage` is restored afterwards. |
| `aMessage` | `string` | User message delivered to the selected provider. |

**Returns:** Assistant reply for this request. Empty on failure. (`string`)

**Remarks**

Temporarily overrides `SystemMessage` with `aSystem`, invokes `Chat(aMessage)` and restores the previous value in a try/finally, even if the request fails. Handy for changing persona or task instructions for a single turn without touching component state. Conversation history is still updated like a regular `Chat` call.

### ChatWithTools

Sends the history with a list of tools and returns the answer or the tool calls of the model.

```csharp
string ChatWithTools(string aMessage, TsgcAIChatToolDefinitions aTools, TsgcAIChatToolCalls aToolCalls);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | User message added to the history first. Empty to continue after the tool results. |
| `aTools` | `TsgcAIChatToolDefinitions` | The tools offered to the model. The caller owns the list. |
| `aToolCalls` | `TsgcAIChatToolCalls` | Filled with the calls of the model, empty when the model answered. The caller owns the list. |

**Returns:** The answer of the model, or the text sent with the tool calls. (`string`)

**Remarks**

When aMessage is not empty it is added to the history as a user turn first; call it with an empty message to continue after AddToolResult. The history is sent with the tools of aTools.

When the model asks for tools, aToolCalls is filled (Id, Name and Arguments of every call), the assistant turn with the calls is stored in the history, and the result is the text the model sent with the calls, often empty. Otherwise aToolCalls.Count is 0 and the result is the answer, stored in the history like Chat does. Add a result for every call before the next request.

Unlike Chat, an error fires OnChatError and is then raised. The request of every provider is built in its own format; see TsgcAIChat Tool Calling. TsgcAIAgent runs this loop for you.

**Example**

```csharp
string answer = chat.ChatWithTools("What is the weather in Paris?", tools, calls);
while (calls.Count > 0)
{
  for (int i = 0; i < calls.Count; i++)
    chat.AddToolResult(calls[i].Id, calls[i].Name, GetWeather(calls[i].Arguments));
  answer = chat.ChatWithTools("", tools, calls);
}
```

### ClearHistory

Removes every message stored in the conversation history.

```csharp
void ClearHistory();
```

**Remarks**

Discards all user and assistant messages kept in the internal history so the next `Chat` or `ChatStream` request starts a fresh conversation. `SystemMessage`, `ChatOptions` and `Provider` are left untouched. Call it between independent sessions or whenever the context window should be reset.

### LoadModelAliasesFromFile

Loads the model aliases from a text or JSON file.

```csharp
void LoadModelAliasesFromFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Text or JSON file with the aliases. |

**Remarks**

The file holds either the `alias=value` lines of ModelAliases or the JSON document of LoadModelAliasesFromJSON: it is read as JSON when the first character that is not blank is `{`. A UTF-8 BOM is skipped. In the text format, blank lines and lines that start with # are skipped, and names and values are trimmed.

The loaded aliases replace the current ones. See TsgcAIChat Model Aliases.

**Example**

```csharp
chat.LoadModelAliasesFromFile("models.txt");
```

### LoadModelAliasesFromJSON

Loads the model aliases from a JSON document.

```csharp
void LoadModelAliasesFromJSON(string aJSON);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aJSON` | `string` | JSON document with an aliases object. |

**Remarks**

The document has an `aliases` object whose members are the aliases: `{"aliases":{"smart":"anthropic:claude-opus-5-5","fast":"gpt-6-luna"}}`. The values use the same syntax as ModelAliases.

The loaded aliases replace the current ones. A document without an aliases object leaves the list empty. A document that is not valid JSON raises **EsgcAIChat** with the text `The model aliases are not a valid JSON document:` and the parser error, and the current aliases are kept.

**Example**

```csharp
chat.LoadModelAliasesFromJSON("{\"aliases\":{\"smart\":\"anthropic:claude-opus-5-5\"," +
  "\"fast\":\"gpt-6-luna\"}}");
```

### LoadModelAliasesFromURL

Downloads the model aliases from a URL.

```csharp
void LoadModelAliasesFromURL(string aURL);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aURL` | `string` | URL of the text or JSON document. |

**Remarks**

Downloads the aliases with the sgc HTTP client and the TLSOptions of the component, following redirects. The answer may use the text format or the JSON format, exactly like LoadModelAliasesFromFile, and the loaded aliases replace the current ones.

The download is synchronous and an HTTP or connection error is raised. Use it to change the models of every installed application from one place.

**Example**

```csharp
chat.LoadModelAliasesFromURL("https://config.example.com/ai/models.json");
```

### ResolveModel

Returns the model id and the provider of an alias.

```csharp
string ResolveModel(string aModel, out TsgcAIChatProvider aProvider);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aModel` | `string` | A model id or an alias. |
| `aProvider` | `out TsgcAIChatProvider` | The provider the request would use. |

**Returns:** The model id the request would send. (`string`)

**Remarks**

Applies ModelAliases to aModel, the same way a request does. A name that is not an alias is returned unchanged and aProvider is the Provider of the component. Nothing is sent.

**Example**

```csharp
TsgcAIChatProvider provider;
string model = chat.ResolveModel("smart", out provider);
if (provider == TsgcAIChatProvider.aicpAnthropic)
  Console.WriteLine("smart is " + model + " on Anthropic");
```


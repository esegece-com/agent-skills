---
name: sgcwebsockets-ai
description: Use for AI and LLM work in Delphi or C++Builder with sgcWebSockets: chat and assistant components, OpenAI chatbots, translation, embeddings, vector databases including Pinecone, text to speech via System, Google and Amazon, audio recording and playback, and MCP client and server components.
compatibility: Requires Delphi 7 to Delphi 13, or C++Builder 2007 to 13. A valid eSeGeCe license is required.
metadata:
  author: eSeGeCe
  version: "2026.11.0"
  product: sgcWebSockets
---

# sgcWebSockets AI and LLM

Components for talking to language models, running tool calling agents,
metering cost, enforcing guardrails, turning speech into text and back, storing
and searching embeddings, and exposing or consuming MCP tools. The components
all live in one unit, `sgcAI`.

Start with `TsgcAIChat` unless you have a reason not to. It is the
provider-agnostic component, and switching model vendors later is then a
one-line change rather than a rewrite.

## When to use this skill

- Send a prompt to OpenAI, Anthropic, Gemini, DeepSeek, Ollama, Grok or Mistral
- Stream a model's reply token by token instead of waiting for all of it
- Keep conversation history and a system prompt across turns
- Create embeddings and search them, in a local file or in Pinecone
- Speak text aloud, or record audio to send to a model
- Expose your Delphi application's functions to an AI agent as MCP tools
- Call someone else's MCP server from Delphi
- Let a model call your Delphi code and MCP tools in a loop until it has an
  answer (`TsgcAIAgent`)
- Name models by role (`fast`, `smart`) and fall back to another provider
  when one is down
- Count tokens and cost per user or session, enforce budgets, export to
  OpenTelemetry (`TsgcAIUsageMeter`)
- Keep personal data away from the provider, limit which tools may run, and
  check structured answers against a JSON Schema (`TsgcAIGuardrails`)
- Refuse an MCP tool whose definition changed since it was trusted

## Install and uses clause

```pascal
uses
  sgcAI;
```

That is enough to create every component in this skill. The enumerations,
collection items and exceptions they use are declared in their own units, so
add those too when your code names them. Every page under `reference/types/`
starts with a `unit:` line that says which one.

| Unit | Declares |
| --- | --- |
| `sgcAI_Chat` | `aicpOpenAI` and the other providers, `TsgcAIChatFallback`, `TsgcAIChatUsage`, `EsgcAIChat` |
| `sgcAI_Agent` | `TsgcAIAgentTool`, `aatpString` and the other parameter types, `aasrCompleted` and the other stop reasons |
| `sgcAI_UsageMeter` | `TsgcAIUsagePrice`, `TsgcAIUsageBudget`, `aubsUser`, `aubpDay` |
| `sgcAI_Guardrails` | `aigaNone`, `aigaNotReadOnly`, `aigaAll` |

## Before you start, ask the developer

Use a structured question tool if your host has one, for example Claude Code's
`AskUserQuestion`. Otherwise ask in chat:

1. **Which provider, and is the key already available?** Every provider needs
   an API key except Ollama, which runs locally. Never hardcode a key into the
   source you generate; read it from configuration or an environment variable.
2. **Streaming or a single reply?** `Chat` blocks and returns the whole answer.
   `ChatStream` delivers it in pieces through `OnChatStream`. A responsive UI
   almost always wants the second.
3. **Does the conversation need memory?** `TsgcAIChat` keeps history and has a
   `SystemMessage`. If the developer wants one-shot calls, say so explicitly and
   call `ClearHistory` between them.
4. **Which model?** `ChatOptions.Model` is a plain string and the valid values
   depend on the provider. Ask rather than guessing a model name, because a
   wrong one fails at the API with an unhelpful message.

## Components in this skill

| Component | Use it for |
| --- | --- |
| `TsgcAIChat` | Provider-agnostic chat, seven vendors, history, streaming |
| `TsgcAIAgent` | Tool calling loop over a `TsgcAIChat`: local tools, methods and MCP tools |
| `TsgcAIUsageMeter` | Token and cost records, prices, budgets, CSV, dataset and OpenTelemetry export |
| `TsgcAIGuardrails` | Allowed and denied tools, approval, PII redaction, JSON Schema check |
| `TsgcAIOpenAIChatBot` | OpenAI-specific chat bot |
| `TsgcAIOpenAIAssistant` | OpenAI Assistants: assistants, threads, runs |
| `TsgcAIOpenAITranslator` | Translation through OpenAI |
| `TsgcAIOpenAIEmbeddings` | Turn text into embedding vectors |
| `TsgcAIDatabaseVectorFile` | Store and query vectors in a local file |
| `TsgcAIDatabaseVectorPinecone` | Store and query vectors in Pinecone |
| `TsgcTextToSpeechSystem` | Speak text using the OS voice |
| `TsgcTextToSpeechGoogle` | Speak text using Google |
| `TsgcTextToSpeechAmazon` | Speak text using Amazon Polly |
| `TsgcAudioRecorderMCI` / `TsgcAudioRecorderWave` | Record microphone audio |
| `TsgcAudioPlayerMCI` | Play audio back |
| `TsgcWSAPIServer_MCP` | Expose your own functions as MCP tools |
| `TsgcWSAPIClient_MCP` | Call an MCP server's tools |

## Quickstart, chat

```pascal
uses
  sgcAI, sgcAI_Chat;

procedure TForm1.FormCreate(Sender: TObject);
begin
  FChat := TsgcAIChat.Create(Self);
  FChat.Provider := aicpAnthropic;
  FChat.ChatOptions.ApiKey := GetApiKeyFromConfig;   // never hardcode this
  FChat.ChatOptions.Model := 'claude-sonnet-4-5';
  FChat.ChatOptions.MaxTokens := 1024;
  FChat.ChatOptions.Temperature := 0.7;
  FChat.SystemMessage := 'You answer in one short paragraph.';
  FChat.MaxHistoryMessages := 20;
  FChat.OnChatStream := ChatStream;
end;

// blocking, returns the whole reply
vAnswer := FChat.Chat('Summarise what a WebSocket handshake does.');

// streaming, pieces arrive on OnChatStream
FChat.ChatStream('Now explain it to a beginner.');
```

`TsgcAIChatProvider` is `(aicpOpenAI, aicpAnthropic, aicpGemini, aicpDeepSeek,
aicpOllama, aicpGrok, aicpMistral)`. Switching vendor means changing that value
and the `Model` string, nothing else.

`ChatAsync` returns an `IsgcFuture<string>` if you would rather await the result
than handle an event. `ChatWithSystem` overrides the system prompt for one call
without disturbing the stored `SystemMessage`.

`ChatOptions.BaseUrl` points the component at a compatible endpoint that is not
the vendor's own, which is how you reach a local Ollama instance or a proxy.

## Quickstart, embeddings and search

Embeddings and the vector store are separate components. You create the vector
with one and store it with the other:

```pascal
FEmbeddings := TsgcAIOpenAIEmbeddings.Create(Self);
FVectors := TsgcAIDatabaseVectorFile.Create(Self);

FVectors.BeginAddData;
try
  FVectors.AddData('the original text', FEmbeddings.GetEmbedding('the original text', ''));
finally
  FVectors.EndAddData;
end;

vHits := FVectors.QueryData(FEmbeddings.GetEmbedding('a question', ''));
```

`BeginAddData` and `EndAddData` bracket a batch of additions, so wrap a bulk
load in them rather than calling `AddData` bare in a loop.
`TsgcAIDatabaseVectorPinecone` has the same shape, so moving from the local file
to Pinecone is mostly a component swap.

## Quickstart, MCP

MCP has two sides and this skill has both. As a client you connect to a server
and call its tools:

```pascal
FMCP := TsgcWSAPIClient_MCP.Create(Self);
// ... transport setup ...
if FMCP.Initialize then
begin
  FMCP.ListTools;
  FMCP.RequestTool('search_docs', vArgumentsJson);
end;
```

`Initialize` performs the MCP handshake and must succeed before anything else.
As a server, `TsgcWSAPIServer_MCP` publishes your own tools, prompts and
resources, and notifies connected agents when the list changes with
`SendNotificationToolsListChanged`.

## Pattern, an agent that runs tools

`TsgcAIAgent` runs the tool calling loop for you: it sends the prompt with the
tool definitions, runs the tools the model asks for, sends the results back and
repeats until the model answers in text. Give it a configured `TsgcAIChat`.

```pascal
uses
  sgcAI, sgcAI_Chat, sgcAI_Agent;

procedure TForm1.DoGetWeather(Sender: TObject; const aArguments: string;
  var aResult: string);
begin
  // aArguments is the JSON object the model sent, aResult goes back to it
  aResult := '{"city":"Paris","sky":"rain","celsius":14}';
end;

procedure TForm1.DoToolApproval(Sender: TObject; const aToolName,
  aArguments: string; var aApproved: Boolean);
begin
  aApproved := MessageDlg(Format('Run %s with %s?', [aToolName, aArguments]),
    mtConfirmation, [mbYes, mbNo], 0) = mrYes;
end;

procedure TForm1.RunAgent;
var
  oTool: TsgcAIAgentTool;
  vAnswer: string;
begin
  FAgent := TsgcAIAgent.Create(Self);
  FAgent.Chat := FChat;                        // a configured TsgcAIChat
  oTool := FAgent.Tools.Add('get_weather', 'Current weather of a city');
  oTool.AddParam('city', aatpString, 'City name');
  oTool.ReadOnly := True;
  oTool.OnExecute := DoGetWeather;
  FAgent.MCPClients.Add(FMCP);                 // also offer an MCP server's tools
  FAgent.OnToolApproval := DoToolApproval;
  FAgent.Options.MaxSteps := 5;
  try
    vAnswer := FAgent.Run('Do I need an umbrella in Paris today?');
    case FAgent.StopReason of
      aasrCompleted:
        Memo1.Lines.Add(vAnswer);
      aasrMaxSteps:
        Memo1.Lines.Add('Stopped after 5 model requests');
      aasrMaxTokens:
        Memo1.Lines.Add('Cut by the token limit of the provider');
      aasrCancelled:
        Memo1.Lines.Add('Cancelled');
    end;
  except
    on E: Exception do
      Memo1.Lines.Add('Error: ' + E.Message);  // StopReason is aasrError
  end;
end;
```

- Tools come from three places: `Tools.Add` plus `AddParam` (or a raw JSON
  Schema in `InputSchema`), `Tools.AddMethod(Self, 'Forecast', 'description')`
  for a public method of an object, and every tool of each client in
  `MCPClients` (turn that off with `Options.ImportMCPTools := False`). A tool
  with no `OnExecute` and no method fires `OnToolCall`.
- Approval: with no guardrails assigned, `OnToolApproval` is asked before every
  tool that is not `ReadOnly`, and only when the event is assigned. With
  `Chat.Guardrails` assigned, its `ToolApproval` decides, and a tool that needs
  approval while the event is not assigned is denied. A denied tool, or a tool
  that raises, becomes an error text the model reads. `Run` does not raise for it.
- `Options.MaxSteps` caps the model requests of one `Run`. `StopReason` says why
  the run ended: `aasrCompleted`, `aasrMaxSteps`, `aasrCancelled`, `aasrError`
  (and `Run` raises) or `aasrMaxTokens`. `Cancel` is thread safe and stops before
  the next request or tool call. `OnStep` reports every model text, tool call,
  tool result and denied tool.

## Pattern, model aliases and fallback

`ChatOptions.Model` can hold an alias instead of a model id. An alias is
`name=model` or `name=provider:model`, so one alias can move the call to another
provider. Fallbacks are tried in order when the request fails with a connection
error, HTTP 5xx, HTTP 429 (after the retries) or an unknown or retired model.
401, 403 and the other 4xx errors do not fall back.

```pascal
procedure TForm1.DoFallback(Sender: TObject; const aFromProvider, aFromModel,
  aToProvider, aToModel, aError: string);
begin
  Memo1.Lines.Add(aFromProvider + ' ' + aFromModel + ' failed (' + aError +
    '), trying ' + aToProvider + ' ' + aToModel);
end;

procedure TForm1.AliasesAndFallback;
var
  oFallback: TsgcAIChatFallback;
begin
  FChat.ModelAliases.Add('fast=gpt-6-luna');
  FChat.ModelAliases.Add('smart=anthropic:claude-opus-5-5');
  FChat.ProviderApiKeys.Add('anthropic=' + GetApiKeyFromConfig('anthropic'));
  FChat.ChatOptions.Model := 'smart';

  oFallback := FChat.Fallbacks.Add;
  oFallback.Provider := aicpGemini;
  oFallback.Model := 'gemini-3-flash';
  oFallback.ApiKey := GetApiKeyFromConfig('gemini');
  FChat.OnFallback := DoFallback;

  FChat.Chat('Summarise the ticket in two lines');
  Memo1.Lines.Add('answered by ' + FChat.LastUsage.Provider + ' ' +
    FChat.LastUsage.Model);
end;
```

`ProviderApiKeys` holds `provider=key` lines (openai, anthropic, gemini,
deepseek, ollama, grok, mistral) for an alias or fallback that moves to a
provider without its own key. `LoadModelAliasesFromFile`,
`LoadModelAliasesFromJSON` and `LoadModelAliasesFromURL` keep the mapping out of
the source, so a model can be retired without a rebuild. History is kept across
a fallback, and `LastUsage` names the provider and model that really answered.

## Pattern, usage, cost and budgets

Assign a `TsgcAIUsageMeter` to `TsgcAIChat.UsageMeter`. Every request is then
recorded with its tokens and cost, keyed by the `UserId` and `SessionId` of the
chat.

```pascal
uses
  sgcAI, sgcAI_Chat, sgcAI_UsageMeter;

procedure TForm1.UsageMeter;
var
  oPrice: TsgcAIUsagePrice;
  oBudget: TsgcAIUsageBudget;
begin
  FMeter := TsgcAIUsageMeter.Create(Self);
  oPrice := FMeter.Prices.Add;
  oPrice.Provider := 'openai';
  oPrice.Model := 'gpt-6*';
  oPrice.InputPerMillion := 1.25;
  oPrice.OutputPerMillion := 10;
  oPrice.CachedPerMillion := 0.125;

  oBudget := FMeter.Budgets.Add;               // every user, 2 per day
  oBudget.Scope := aubsUser;
  oBudget.Period := aubpDay;
  oBudget.MaxCost := 2;

  FMeter.OpenTelemetry.Endpoint := 'http://localhost:4318';
  FMeter.OpenTelemetry.ServiceName := 'invoice-assistant';
  FMeter.OpenTelemetry.Enabled := True;

  FChat.UserId := 'user-1';
  FChat.UsageMeter := FMeter;
  try
    FChat.Chat('Hello');
  except
    on E: EsgcAIChat do
      ShowMessage(E.Message);                  // the budget refused the request
  end;
  ShowMessage(Format('user-1 spent %.6f %s', [FMeter.TotalCost('user-1'),
    FMeter.Currency]));
end;
```

Prices are per million tokens and the model may end in `*`. Load a price list
with `Prices.LoadFromJSON` or `Prices.LoadFromFile` rather than hardcoding it.
A budget is checked before every request. With `BlockWhenExceeded` (the
default) the request is refused with `EsgcAIChat`. Set it to False for an alert
only, through `OnBudgetExceeded`. `TotalCost` and `TotalTokens` take an
optional user and session, `SaveToCSV`, `ToCSV` and `ExportToDataSet` export
the records, and `OnRecord` fires for each one.

## Pattern, guardrails

Assign a `TsgcAIGuardrails` to `TsgcAIChat.Guardrails`. It applies to that chat
and to every `TsgcAIAgent` that uses the chat.

```pascal
uses
  sgcAI, sgcAI_Chat, sgcAI_Guardrails;

procedure TForm1.Guardrails;
begin
  FGuard := TsgcAIGuardrails.Create(Self);
  FGuard.AllowedTools.Add('read_*');
  FGuard.AllowedTools.Add('search_*');
  FGuard.DeniedTools.Add('*delete*');
  FGuard.ToolApproval := aigaNotReadOnly;
  FGuard.PII.Enabled := True;
  FGuard.PII.CustomPatterns.Add('EmployeeId=EMP-####');
  FGuard.Schema.Enabled := True;
  FGuard.Schema.JSONSchema := '{"type":"object","properties":' +
    '{"price":{"type":"number","minimum":0}},"required":["price"]}';
  FGuard.OnSchemaViolation := DoSchemaViolation;
  FChat.Guardrails := FGuard;
end;
```

- Tool names match wildcard patterns. `DeniedTools` wins over `AllowedTools`,
  and a non empty `AllowedTools` blocks every tool it does not match.
  `IsToolAllowed` tests a name, `OnToolBlocked` reports a blocked call.
- `ToolApproval` is `aigaNone`, `aigaNotReadOnly` (default) or `aigaAll`. The
  question itself is `TsgcAIAgent.OnToolApproval`.
- With `PII.Enabled`, emails, phone numbers, cards and the like are replaced by
  placeholders such as `[EMAIL_1]` before the request leaves the application,
  and the originals come back in the answer. `PII.Kinds` picks the built in
  kinds and `CustomPatterns` adds `Name=pattern` lines. Call `ClearRedactions`
  when a new conversation starts. `Redact` and `Restore` work on any text.
- `Schema` checks structured answers (`ResponseFormat` `rfJSON` or
  `rfJSONSchema`, for example `ChatJSON`). An invalid answer fires
  `OnSchemaViolation` and the call raises `EsgcAIChat`.

## Pattern, MCP tool pinning

Tool pinning protects an MCP client against a server that changes a tool after
you trusted it. The pin is a hash of the tool's name, description, input schema
and annotations. A tool whose definition changed is blocked until it is pinned
again.

```pascal
procedure TForm1.DoMCPToolChanged(Sender: TObject; const aToolName, aOldHash,
  aNewHash: string; var aAccept: Boolean);
begin
  Memo1.Lines.Add(Format('Tool %s changed: %s -> %s', [aToolName, aOldHash,
    aNewHash]));
  aAccept := False;  // stays blocked until someone reviews it and calls PinTool
end;

procedure TForm1.Pinning;
begin
  FMCP.MCPOptions.ToolPinning.Enabled := True;
  FMCP.MCPOptions.ToolPinning.FileName := 'mcp_pins.json';
  FMCP.OnMCPToolChanged := DoMCPToolChanged;

  // later, after a review of the new definition
  if FMCP.IsToolBlocked('create_invoice') then
    FMCP.PinTool('create_invoice');
end;
```

New tools are trusted on first use while `ToolPinning.AutoPinNewTools` is True
(the default). `GetToolsList`, `ListTools` and `TsgcAIAgent` skip blocked tools,
and `CallTool` and `RequestTool` raise on one. `UnpinTool` and `ClearPins`
forget pins, also in `FileName`.

## Things that catch people out

- Never write an API key into generated source. Read it from configuration.
  A key committed to a repository has to be rotated, not deleted.
- `Chat` blocks the calling thread. In a GUI that freezes the window for the
  whole round trip, which can be many seconds. Use `ChatStream` or `ChatAsync`.
- `MaxHistoryMessages` caps what is resent each turn. Setting it high raises
  cost on every single call, because the whole history goes with each request.
- Model names are provider-specific strings, not an enumeration, so nothing
  catches a typo at compile time. A wrong name surfaces as an API error.
- The MCP client must `Initialize` before listing or calling tools. Calling
  `RequestTool` first gets you a protocol error rather than a result.
- `TsgcAIAgent.Tools.AddMethod` reads the method through extended RTTI, so it
  needs Delphi 2010 or later and raises on Delphi 7 to 2009. Use `Tools.Add`
  with `OnExecute` there.
- An agent that runs out of `MaxSteps` stops with `aasrMaxSteps` and returns
  the last text, not an error. Check `StopReason` before trusting the answer.
- Fallback never hides a wrong or expired API key: 401 and 403 do not fall back.

## Routing

- **Find a component**: `reference/components-index.md` lists every component, its `unit`, and its edition, grouped by Reg module.
- **Uses clause**: add the component's `unit:` value (shown on its API page) to your `uses` clause. Nothing compiles without it.
- **API detail**: `reference/api/<Component>.md` has the Properties, Events and Methods, each in both Delphi and C++Builder form. Where the help documents a component, the page also opens with an `Overview` section (what it is and how to set it up) and ends with `Method details` (parameters, return value, remarks and examples for each documented method).
- **Option / enum / event types**: property and event types link to `reference/types/<TypeName>.md`, which documents the sub-properties of option classes, the values of enums, and the parameter list of event handlers.
- **Examples**: `examples/index.md` is the full demo catalog; `examples/<Component>.md` is a focused, real usage snippet for the most-used components.
- **Concepts**: `concepts/overview.md` (getting started + uses-clause rule) and `concepts/editions-and-features.md` (which components your edition includes).
- **Bundled resources**: `concepts/resources.md` lists the browser-side assets (JavaScript, HTML, CSS) the server components serve or embed, so a browser client works without an external CDN.
- **Version history**: `reference/history.md` lists what changed in each sgcWebSockets release.

## Editions

Components are gated by edition (Professional, Enterprise, All-Access) or by a feature define. Check the edition column in the components index, or `concepts/editions-and-features.md`, before relying on a component.

Only public and published members are documented. Method bodies, private fields and protected members are intentionally not included.


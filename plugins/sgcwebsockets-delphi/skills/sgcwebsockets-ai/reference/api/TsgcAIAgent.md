# TsgcAIAgent

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Runs the tool loop of an AI model: offers your tools and the tools of your MCP servers, runs the calls and returns the final answer.

TsgcAIAgent runs the tool loop of an AI model for you. You give it a TsgcAIChat, your own tools and, optionally, MCP clients. Run sends the prompt with the tools, executes the tools the model asks for, sends the results back and asks again, until the model answers with text. The agent works with every provider of TsgcAIChat: OpenAI, Anthropic, Gemini, DeepSeek, Ollama, Grok and Mistral.

### How It Works

- Run builds the list of tools: the enabled local Tools first, then the tools of every client of MCPClients.
- The prompt and the tools are sent with ChatWithTools of Chat.
- For every tool call, the agent checks the tool, asks OnToolApproval when the tool needs approval, runs it and stores the result in the history of the chat.
- The model is asked again with the results. The loop stops when the model answers with text, after Options.MaxSteps model requests, when Cancel is called, or on an error. StopReason tells which one.
- Every step is reported in OnStep and the tokens of every model request in OnUsage.

### Quick Start

```pascal
oChat.Provider := aicpAnthropic;
oChat.ChatOptions.ApiKey := 'API_KEY';
oChat.ChatOptions.Model := 'claude-opus-5-5';

oAgent.Chat := oChat;
oTool := oAgent.Tools.Add('get_weather', 'Current weather of a city');
oTool.AddParam('city', aatpString, 'City name');
oTool.ReadOnly := True;
oTool.OnExecute := DoGetWeather;
oAgent.OnStep := oAgentStep;

vAnswer := oAgent.Run('Do I need an umbrella in Paris today?');
Memo1.Lines.Add(vAnswer);
```

```cpp
oChat->Provider = aicpAnthropic;
oChat->ChatOptions->ApiKey = "API_KEY";
oChat->ChatOptions->Model = "claude-opus-5-5";

oAgent->Chat = oChat;
TsgcAIAgentTool *oTool = oAgent->Tools->Add("get_weather", "Current weather of a city");
oTool->AddParam("city", aatpString, "City name");
oTool->ReadOnly = true;
oTool->OnExecute = DoGetWeather;
oAgent->OnStep = oAgentStep;

String vAnswer = oAgent->Run("Do I need an umbrella in Paris today?");
Memo1->Lines->Add(vAnswer);
```

The handler of the tool receives the arguments as a JSON object and returns the result as text:

```pascal
procedure TForm1.DoGetWeather(Sender: TObject; const aArguments: string;
  var aResult: string);
begin
  // aArguments is a JSON object, for example {"city":"Paris"}
  aResult := '{"city":"Paris","celsius":18,"sky":"rain"}';
end;
```

```cpp
void __fastcall TForm1::DoGetWeather(TObject *Sender, const String aArguments,
  String &aResult)
{
  // aArguments is a JSON object, for example {"city":"Paris"}
  aResult = "{\"city\":\"Paris\",\"celsius\":18,\"sky\":\"rain\"}";
}
```

### Tools

A tool can be a local tool with an OnExecute handler, a public method of an object added with AddMethod (Delphi 2010 or newer), or a tool of an MCP server. Tools that change data can ask for approval first, and TsgcAIGuardrails can allow, deny or require approval for tools by name. Agent tools describes every kind and the order in which the checks run.

**Events**

- OnStep: Fired for every step of a run: model text, tool call, tool result, denied tool and final answer.
- OnToolCall: Fired for a local tool that has no OnExecute handler and no method.
- OnToolApproval: Fired before a tool that needs approval runs.
- OnUsage: Fired with the tokens of every model request of a run.

### Guides

- Agent tools: local tools, AddMethod, MCP tools, read only tools and approval.
- Agent loop: steps, MaxSteps, Cancel, StopReason and errors.
- TsgcAIChat Tool Calling: the tool calling methods of TsgcAIChat that the agent uses.

### Platforms

TsgcAIAgent compiles from Delphi 7 to Delphi 13 on every platform TsgcAIChat supports. AddMethod needs the extended RTTI of Delphi 2010 or newer; on older compilers it raises an exception, so use Tools.Add and the OnExecute event of the tool there.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chat: TsgcAI_Chat` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) | `__property TsgcAI_Chat * Chat;` | The TsgcAIChat that sends the model requests of every run. |
| `Tools: TsgcAIAgentTools` | [TsgcAIAgentTools](../types/TsgcAIAgentTools.md) | `__property TsgcAIAgentTools * Tools;` | Local tools offered to the model: name, parameters, read only flag and handler. |
| `Options: TsgcAIAgentOptions` | [TsgcAIAgentOptions](../types/TsgcAIAgentOptions.md) | `__property TsgcAIAgentOptions * Options;` | MaxSteps and ImportMCPTools. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `Running: Boolean (read-only)` | `Boolean` | `__property bool Running /* read-only */;` | True while Run executes. |
| `StopReason: TsgcAIAgentStopReason (read-only)` | [TsgcAIAgentStopReason](../types/TsgcAIAgentStopReason.md) | `__property TsgcAIAgentStopReason StopReason /* read-only */;` | Why the last Run stopped: answer, MaxSteps, Cancel, token limit or error. |
| `StepCount: Integer (read-only)` | `Integer` | `__property int StepCount /* read-only */;` | Number of OnStep steps of the last Run. |
| `MCPClients: TsgcAIAgentMCPClients (read-only)` | [TsgcAIAgentMCPClients](../types/TsgcAIAgentMCPClients.md) | `__property TsgcAIAgentMCPClients * MCPClients /* read-only */;` | MCP clients whose tools are imported and offered to the model. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStep: TsgcAIAgentStepEvent` | [TsgcAIAgentStepEvent](../types/TsgcAIAgentStepEvent.md) | `__property TsgcAIAgentStepEvent OnStep;` | Fired for every step of a run: model text, tool call, tool result, denied tool and final answer. |
| `OnToolCall: TsgcAIAgentToolCallEvent` | [TsgcAIAgentToolCallEvent](../types/TsgcAIAgentToolCallEvent.md) | `__property TsgcAIAgentToolCallEvent OnToolCall;` | Fired for a local tool that has no OnExecute handler and no method. |
| `OnToolApproval: TsgcAIAgentToolApprovalEvent` | [TsgcAIAgentToolApprovalEvent](../types/TsgcAIAgentToolApprovalEvent.md) | `__property TsgcAIAgentToolApprovalEvent OnToolApproval;` | Fired before a tool that needs approval runs. |
| `OnUsage: TsgcAIChatUsageEvent` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) | `__property TsgcAIChatUsageEvent OnUsage;` | Fired with the tokens of every model request of a run. |

## Methods

Delphi

```pascal
function Run(const aPrompt: string): string;
procedure Cancel;
```

C++Builder

```cpp
UnicodeString __fastcall Run(const UnicodeString aPrompt);
void __fastcall Cancel();
```

| Methods | Description |
| --- | --- |
| `Run` | Sends a prompt, runs the tools the model asks for and returns the final answer. |
| `Cancel` | Stops the current run before the next model request or tool call. |

## Method details

### Run

Sends a prompt, runs the tools the model asks for and returns the final answer.

```pascal
function Run(const aPrompt: string): string;
```

```cpp
UnicodeString __fastcall Run(const UnicodeString aPrompt);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrompt` | `const string` | The user message. It is added to the conversation history of the chat. |

**Returns:** The final answer of the model, cut when it reached the token limit. When the run stops on MaxSteps, on Cancel or on a cut answer with tool calls, the last text the model sent with its tool calls, or an empty string. (`string`)

**Remarks**

Run builds the list of tools (the enabled local Tools, then the tools of MCPClients), sends the prompt with ChatWithTools of Chat and executes the tools the model asks for. The results go back to the model with AddToolResult and the model is asked again, until it answers with text, an answer is cut by the token limit, Options.MaxSteps model requests are sent, Cancel is called or an error happens. StopReason tells which one.

Run is synchronous: it returns when the run stops. Every step is reported in OnStep and the tokens of every model request in OnUsage.

Run raises an exception when Chat is not assigned, when the agent is already running, and when the chat or an event handler raises. In that last case StopReason is aasrError, every open tool call gets an error result so the history stays valid, and the exception is raised again. Tool errors do not stop the run: the model receives `Error: <message>` as the result. See Agent loop.

**Example**

```pascal
try
  vAnswer := oAgent.Run('What is the weather in Paris?');
  Memo1.Lines.Add(vAnswer);
except
  on E: Exception do
    Memo1.Lines.Add('Error: ' + E.Message);
end;
```

```cpp
try
{
  String vAnswer = oAgent->Run("What is the weather in Paris?");
  Memo1->Lines->Add(vAnswer);
}
catch (Exception &E)
{
  Memo1->Lines->Add("Error: " + E.Message);
}
```

### Cancel

Stops the current run before the next model request or tool call.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

**Remarks**

Sets a thread safe flag. Run reads it before every model request and before every tool execution, also right after the aaskToolCall step, so calling Cancel from OnStep stops that call. Run then returns the last text the model sent with its tool calls and StopReason is aasrCancelled.

Tool calls that did not run receive the result `Error: the run was cancelled before tool <name> ran`, so the history of the chat stays valid and the next Run works. Run blocks the thread that calls it: to cancel from a button, call Run from a worker thread. Each Run clears the flag when it starts.

**Example**

```pascal
// from OnStep, from a timer or from another thread
oAgent.Cancel;
```

```cpp
oAgent->Cancel();
```


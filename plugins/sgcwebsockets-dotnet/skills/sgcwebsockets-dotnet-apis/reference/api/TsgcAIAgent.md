# TsgcAIAgent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
chat.Provider = TsgcAIChatProvider.aicpAnthropic;
chat.ChatOptions.ApiKey = "API_KEY";
chat.ChatOptions.Model = "claude-opus-5-5";

agent.Chat = chat;
TsgcAIAgentTool tool = agent.Tools.Add("get_weather", "Current weather of a city");
tool.AddParam("city", TsgcAIAgentToolParamType.aatpString, "City name");
tool.ReadOnly = true;
tool.OnExecute += OnGetWeather;
agent.OnStep += OnAgentStep;

string answer = agent.Run("Do I need an umbrella in Paris today?");
Console.WriteLine(answer);
```

The handler of the tool receives the arguments as a JSON object and returns the result as text:

```csharp
void OnGetWeather(object sender, string aArguments, ref string aResult)
{
  // aArguments is a JSON object, for example {"city":"Paris"}
  aResult = "{\"city\":\"Paris\",\"celsius\":18,\"sky\":\"rain\"}";
}
```

### Tools

A tool can be a local tool with an OnExecute handler, a public method of an object added with AddMethod (Delphi 2010 or newer), or a tool of an MCP server. Tools that change data can ask for approval first, and TsgcAIGuardrails can allow, deny or require approval for tools by name. Agent tools describes every kind and the order in which the checks run.

### Guides

- Agent tools: local tools, AddMethod, MCP tools, read only tools and approval.
- Agent loop: steps, MaxSteps, Cancel, StopReason and errors.
- TsgcAIChat Tool Calling: the tool calling methods of TsgcAIChat that the agent uses.

### Platforms

TsgcAIAgent compiles from Delphi 7 to Delphi 13 on every platform TsgcAIChat supports. AddMethod needs the extended RTTI of Delphi 2010 or newer; on older compilers it raises an exception, so use Tools.Add and the OnExecute event of the tool there.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAI_Chat Chat { get; set; }` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) | The TsgcAIChat that sends the model requests of every run. |
| `TsgcAIAgentMCPClients MCPClients { get; }` | [TsgcAIAgentMCPClients](../types/TsgcAIAgentMCPClients.md) | MCP clients whose tools are imported and offered to the model. |
| `TsgcAIAgentOptions Options { get; set; }` | [TsgcAIAgentOptions](../types/TsgcAIAgentOptions.md) | MaxSteps and ImportMCPTools. |
| `bool Running { get; }` | `bool` | True while Run executes. |
| `int StepCount { get; }` | `int` | Number of OnStep steps of the last Run. |
| `TsgcAIAgentStopReason StopReason { get; }` | [TsgcAIAgentStopReason](../types/TsgcAIAgentStopReason.md) | Why the last Run stopped: answer, MaxSteps, Cancel, token limit or error. |
| `TsgcAIAgentTools Tools { get; set; }` | [TsgcAIAgentTools](../types/TsgcAIAgentTools.md) | Local tools offered to the model: name, parameters, read only flag and handler. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnStep` | [TsgcAIAgentStepEvent](../types/TsgcAIAgentStepEvent.md) | Fired for every step of a run: model text, tool call, tool result, denied tool and final answer. |
| `OnToolApproval` | [TsgcAIAgentToolApprovalEvent](../types/TsgcAIAgentToolApprovalEvent.md) | Fired before a tool that needs approval runs. |
| `OnToolCall` | [TsgcAIAgentToolCallEvent](../types/TsgcAIAgentToolCallEvent.md) | Fired for a local tool that has no OnExecute handler and no method. |
| `OnUsage` | [TsgcAIChatUsageEvent](../types/TsgcAIChatUsageEvent.md) | Fired with the tokens of every model request of a run. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Cancel()` | `void` | Stops the current run before the next model request or tool call. |
| `string Run(string aPrompt)` | `string` | Sends a prompt, runs the tools the model asks for and returns the final answer. |

## Method details

### Cancel

Stops the current run before the next model request or tool call.

```csharp
void Cancel();
```

**Remarks**

Sets a thread safe flag. Run reads it before every model request and before every tool execution, also right after the aaskToolCall step, so calling Cancel from OnStep stops that call. Run then returns the last text the model sent with its tool calls and StopReason is aasrCancelled.

Tool calls that did not run receive the result `Error: the run was cancelled before tool <name> ran`, so the history of the chat stays valid and the next Run works. Run blocks the thread that calls it: to cancel from a button, call Run from a worker thread. Each Run clears the flag when it starts.

**Example**

```csharp
agent.Cancel();
```

### Run

Sends a prompt, runs the tools the model asks for and returns the final answer.

```csharp
string Run(string aPrompt);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrompt` | `string` | The user message. It is added to the conversation history of the chat. |

**Returns:** The final answer of the model, cut when it reached the token limit. When the run stops on MaxSteps, on Cancel or on a cut answer with tool calls, the last text the model sent with its tool calls, or an empty string. (`string`)

**Remarks**

Run builds the list of tools (the enabled local Tools, then the tools of MCPClients), sends the prompt with ChatWithTools of Chat and executes the tools the model asks for. The results go back to the model with AddToolResult and the model is asked again, until it answers with text, an answer is cut by the token limit, Options.MaxSteps model requests are sent, Cancel is called or an error happens. StopReason tells which one.

Run is synchronous: it returns when the run stops. Every step is reported in OnStep and the tokens of every model request in OnUsage.

Run raises an exception when Chat is not assigned, when the agent is already running, and when the chat or an event handler raises. In that last case StopReason is aasrError, every open tool call gets an error result so the history stays valid, and the exception is raised again. Tool errors do not stop the run: the model receives `Error: <message>` as the result. See Agent loop.

**Example**

```csharp
try
{
  string answer = agent.Run("What is the weather in Paris?");
  Console.WriteLine(answer);
}
catch (Exception e)
{
  Console.WriteLine("Error: " + e.Message);
}
```


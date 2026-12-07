# TsgcOpenAIClass_Run

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string AsString { get; }` | `string` |
| `string AssistantId { get; set; }` | `string` |
| `int CancelledAt { get; set; }` | `int` |
| `int CompletedAt { get; set; }` | `int` |
| `int CreatedAt { get; set; }` | `int` |
| `int ExpiresAt { get; set; }` | `int` |
| `int FailedAt { get; set; }` | `int` |
| `string Id { get; set; }` | `string` |
| `string IncompleteDetails { get; set; }` | `string` |
| `string Instructions { get; set; }` | `string` |
| `TsgcOpenAIClass_Last_Error LastError { get; set; }` | [TsgcOpenAIClass_Last_Error](TsgcOpenAIClass_Last_Error.md) |
| `int MaxCompletionTokens { get; set; }` | `int` |
| `int MaxPromptTokens { get; set; }` | `int` |
| `List<string> MetaData { get; set; }` | `List<string>` |
| `string Model { get; set; }` | `string` |
| `string Raw { get; }` | `string` |
| `TsgcOpenAIClass_RequiredAction RequiredAction { get; set; }` | [TsgcOpenAIClass_RequiredAction](TsgcOpenAIClass_RequiredAction.md) |
| `string ResponseFormat { get; set; }` | `string` |
| `int StartedAt { get; set; }` | `int` |
| `string Status { get; set; }` | `string` |
| `double Temperature { get; set; }` | `double` |
| `string ThreadId { get; set; }` | `string` |
| `TsgcOpenAIClass_ToolChoice ToolChoice { get; set; }` | [TsgcOpenAIClass_ToolChoice](TsgcOpenAIClass_ToolChoice.md) |
| `TsgcOpenAIClass_Assistant_Tool[] Tools { get; set; }` | [TsgcOpenAIClass_Assistant_Tool[]](TsgcOpenAIClass_Assistant_Tool.md) |
| `double TopP { get; set; }` | `double` |
| `TsgcOpenAIClass_TruncationStrategy TruncationStrategy { get; set; }` | [TsgcOpenAIClass_TruncationStrategy](TsgcOpenAIClass_TruncationStrategy.md) |
| `TsgcOpenAIClass_Usage Usage { get; set; }` | [TsgcOpenAIClass_Usage](TsgcOpenAIClass_Usage.md) |
| `string _Object { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Read(string aJSON)` | `void` |


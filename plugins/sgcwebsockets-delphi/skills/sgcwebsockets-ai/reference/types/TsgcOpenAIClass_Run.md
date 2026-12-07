# TsgcOpenAIClass_Run

kind: class
unit: sgcHTTP_API_OpenAI

## Properties

| Delphi | Type |
| --- | --- |
| `Id: string` | `string` |
| `_Object: string` | `string` |
| `CreatedAt: Integer` | `Integer` |
| `ThreadId: string` | `string` |
| `AssistantId: string` | `string` |
| `Status: string` | `string` |
| `RequiredAction: TsgcOpenAIClass_RequiredAction` | [TsgcOpenAIClass_RequiredAction](./TsgcOpenAIClass_RequiredAction.md) |
| `LastError: TsgcOpenAIClass_Last_Error` | [TsgcOpenAIClass_Last_Error](./TsgcOpenAIClass_Last_Error.md) |
| `ExpiresAt: Integer` | `Integer` |
| `StartedAt: Integer` | `Integer` |
| `CancelledAt: Integer` | `Integer` |
| `FailedAt: Integer` | `Integer` |
| `CompletedAt: Integer` | `Integer` |
| `IncompleteDetails: string` | `string` |
| `Model: string` | `string` |
| `Instructions: string` | `string` |
| `Tools: TsgcOpenAIArray_Assistant_Tools` | `TsgcOpenAIArray_Assistant_Tools` |
| `MetaData: TStringList` | `TStringList` |
| `Usage: TsgcOpenAIClass_Usage` | [TsgcOpenAIClass_Usage](./TsgcOpenAIClass_Usage.md) |
| `Temperature: Double` | `Double` |
| `TopP: Double` | `Double` |
| `MaxPromptTokens: Integer` | `Integer` |
| `MaxCompletionTokens: Integer` | `Integer` |
| `TruncationStrategy: TsgcOpenAIClass_TruncationStrategy` | [TsgcOpenAIClass_TruncationStrategy](./TsgcOpenAIClass_TruncationStrategy.md) |
| `ToolChoice: string` | `string` |
| `ResponseFormat: string` | `string` |
| `AsString: string (read-only)` | `string` |
| `Raw: string (read-only)` | `string` |

## Methods

```pascal
procedure Read(const aJSON: string);
```


# TsgcOpenAIClass_Run

kind: class
unit: sgcHTTP_API_OpenAI

## Properties

| Delphi | Type |
| --- | --- |
| `Id` |  |
| `_Object: string` | `string` |
| `CreatedAt` |  |
| `ThreadId` |  |
| `AssistantId: string` | `string` |
| `Status` |  |
| `RequiredAction: TsgcOpenAIClass_RequiredAction` | [TsgcOpenAIClass_RequiredAction](./TsgcOpenAIClass_RequiredAction.md) |
| `LastError` |  |
| `ExpiresAt` |  |
| `StartedAt` |  |
| `CancelledAt: Integer` | `Integer` |
| `FailedAt: Integer` | `Integer` |
| `CompletedAt: Integer` | `Integer` |
| `IncompleteDetails: string` | `string` |
| `Model: string` | `string` |
| `Instructions` |  |
| `Tools` |  |
| `MetaData` |  |
| `Usage` |  |
| `Temperature` |  |
| `TopP` |  |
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


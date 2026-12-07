# TsgcOpenAIClass_Message

kind: class
unit: sgcHTTP_API_OpenAI

## Properties

| Delphi | Type |
| --- | --- |
| `Id: string` | `string` |
| `_Object: string` | `string` |
| `CreatedAt: Integer` | `Integer` |
| `ThreadId: string` | `string` |
| `Status: string` | `string` |
| `IncompleteDetails: string` | `string` |
| `CompletedAt: Integer` | `Integer` |
| `IncompleteAt: Integer` | `Integer` |
| `Role: string` | `string` |
| `Content: TsgcOpenAIArray_MessageContent` | `TsgcOpenAIArray_MessageContent` |
| `AssistantId: string` | `string` |
| `RunId: string` | `string` |
| `Attachments: TsgcOpenAIArray_Message_Attachments` | `TsgcOpenAIArray_Message_Attachments` |
| `ContentText: string` | `string` |
| `MetaData: TStringList` | `TStringList` |
| `AsString: string (read-only)` | `string` |
| `Raw: string (read-only)` | `string` |

## Methods

```pascal
procedure Read(const aJSON: string);
```


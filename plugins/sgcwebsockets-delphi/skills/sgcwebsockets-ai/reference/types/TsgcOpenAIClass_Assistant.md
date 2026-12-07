# TsgcOpenAIClass_Assistant

kind: class
unit: sgcHTTP_API_OpenAI

## Properties

| Delphi | Type |
| --- | --- |
| `Id: string` | `string` |
| `_Object: string` | `string` |
| `CreatedAt: Integer` | `Integer` |
| `Name: string` | `string` |
| `Description: string` | `string` |
| `Model: string` | `string` |
| `Instructions: string` | `string` |
| `Tools: TsgcOpenAIArray_Assistant_Tools` | `TsgcOpenAIArray_Assistant_Tools` |
| `ToolResources: TsgcOpenAIClass_Assistant_Resources` | [TsgcOpenAIClass_Assistant_Resources](./TsgcOpenAIClass_Assistant_Resources.md) |
| `MetaData: TStringList` | `TStringList` |
| `Temperature: Double` | `Double` |
| `TopP: Double` | `Double` |
| `ResponseFormat: string` | `string` |
| `AsString: string (read-only)` | `string` |
| `Raw: string (read-only)` | `string` |

## Methods

```pascal
procedure Read(const aJSON: string);
```


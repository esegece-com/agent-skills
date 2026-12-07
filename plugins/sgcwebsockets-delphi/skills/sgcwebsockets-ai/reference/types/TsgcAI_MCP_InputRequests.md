# TsgcAI_MCP_InputRequests

kind: class
unit: sgcAI_MCP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Capabilities: TStrings (read-only)` | `TStrings` |
| `Text: string (read-only)` | `string` |
| `RequestState: string` | `string` |

## Methods

```pascal
procedure AddRequest(const aKey, aMethod, aParamsJSON: string);
procedure AddElicitation(const aKey, aMessage, aRequestedSchemaJSON : string);
procedure AddElicitationURL(const aKey, aMessage, aURL: string);
procedure AddSampling(const aKey, aMessagesJSON, aSystemPrompt: string; aMaxTokens: Integer);
procedure AddRoots(const aKey: string);
procedure Clear;
function IsInputRequired: Boolean;
```


# TsgcAI_MCP_Server_Listener

kind: class
unit: sgcAI_MCP_Server

## Properties

| Delphi | Type |
| --- | --- |
| `Completed: Boolean (read-only)` | `Boolean` |
| `IdType: TsgcAI_MCP_JSON_ID_Type` | [TsgcAI_MCP_JSON_ID_Type](./TsgcAI_MCP_JSON_ID_Type.md) |
| `SubscriptionId: string` | `string` |
| `Transport: TsgcAI_MCP_Transport` | [TsgcAI_MCP_Transport](./TsgcAI_MCP_Transport.md) |
| `ToolsListChanged: Boolean` | `Boolean` |
| `PromptsListChanged: Boolean` | `Boolean` |
| `ResourcesListChanged: Boolean` | `Boolean` |
| `ResourceSubscriptions: TStringList (read-only)` | `TStringList` |
| `ServerInfoName: string` | `string` |
| `ServerInfoVersion: string` | `string` |

## Methods

```pascal
function Matches(const aMethod, aUri: string): Boolean;
function GetAcknowledged: string;
function GetNotification(const aMethod: string; const aUri: string = ''): string;
function GetCompleteResponse: string;
procedure Enqueue(const aText: string);
function Dequeue(const aList: TStrings): Boolean;
procedure Complete;
```


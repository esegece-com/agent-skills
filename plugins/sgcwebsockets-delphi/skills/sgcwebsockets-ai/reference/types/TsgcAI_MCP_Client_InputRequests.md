# TsgcAI_MCP_Client_InputRequests

kind: class
unit: sgcAI_MCP_Client

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Keys[Index: Integer]: string (read-only)` | `string` |
| `Methods[Index: Integer]: string (read-only)` | `string` |
| `Params[Index: Integer]: string (read-only)` | `string` |
| `Responses[Index: Integer]: string (read-only)` | `string` |

## Methods

```pascal
procedure Clear;
procedure Add(const aKey, aMethod, aParams: string);
procedure Read(const aInputRequests: string);
function IndexOfKey(const aKey: string): Integer;
function IsCompleted: Boolean;
function GetInputResponsesJSON: string;
procedure SetResponse(const aKey, aResultJSON: string);
procedure SetElicitationAccept(const aKey, aContentJSON: string);
procedure SetElicitationDecline(const aKey: string);
procedure SetRoots(const aKey, aRootsJSON: string);
```


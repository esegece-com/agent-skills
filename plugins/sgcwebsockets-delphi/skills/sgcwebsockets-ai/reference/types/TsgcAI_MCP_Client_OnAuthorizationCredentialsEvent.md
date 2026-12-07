# TsgcAI_MCP_Client_OnAuthorizationCredentialsEvent

kind: event handler type
unit: sgcAI_MCP_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aIssuer: string; const aCredentials: TsgcAI_MCP_Client_AuthorizationCredentials; aSave: Boolean) of object
```


# TsgcAI_MCP_Client_OnDiscoverEvent

kind: event handler type
unit: sgcAI_MCP_Client

A handler assigned to this event must match this signature:

```pascal
procedure(Sender: TObject; const aRequest: TsgcAI_MCP_Request_ServerDiscover; const aResponse: TsgcAI_MCP_Response_ServerDiscover; var Accept: Boolean) of object
```

